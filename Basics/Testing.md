Karafka provides a dedicated testing library, [`karafka-testing`](https://github.com/karafka/karafka-testing), designed to facilitate testing Karafka producers and consumers without the need to run Kafka server. This library effectively mocks Kafka interactions, allowing developers to write and run tests for consumers and producers in an isolated environment. The primary aim of `karafka-testing` is to eliminate the complexities and overhead of connecting to an actual Kafka cluster, starting consumers, and managing producers during testing. This approach significantly reduces the setup time and resources needed for testing Kafka-related functionalities.

By focusing solely on consumer and producer interactions, `karafka-testing` provides a lightweight, efficient solution for developers to ensure the integrity of message handling in their applications without depending on a live Kafka setup.

!!! note "Testing Scope Limitations"

    `karafka-testing` does not support testing of all Kafka functionalities.

    Specifically, `karafka-testing` does not support testing of the Admin API or any Web UI interactions. Testing consumers also does not trigger instrumentation events, so tests do not cover instrumentation-based logging or monitoring. Pro filters, such as delayed topics and parallel segments, are not applied either (see [Limitations](#limitations)).

## Setting Up Karafka Testing with RSpec

This section guides you through integrating the Karafka testing library with RSpec. Follow these straightforward setup steps to configure your testing environment.

### Installation

Add this gem to your Gemfile in the `test` group:

```ruby
group :test do
  gem 'karafka-testing'
  gem 'rspec'
end
```

In your `spec_helper.rb` file, perform the following steps:

- require the karafka entrypoint (only if you do not use Ruby on Rails)
- require the helpers
- include appropriate helpers

```ruby
# Require entrypoint only when not using Rails, in Rails it happens automatically
require './karafka'
require 'karafka/testing/rspec/helpers'

RSpec.configure do |config|
  config.include Karafka::Testing::RSpec::Helpers
end
```

Once included in your RSpec setup, this library will provide you with a special `#karafka` object that contains five methods which you can use within your specs:

- `#consumer_for` - the method creates a consumer instance for the desired topic.
- `#produce` - the method sends message to the consumer instance.
- `#produce_to` - the method sends a message to a specific consumer instance (useful when multiple consumer groups listen to the same topic, or to send a message to a consumer other than the one you test).
- `#produced_messages` - the method contains all the messages "sent" to Kafka during spec execution.
- `#consumer_messages` - the method returns all messages delivered to consumers in the spec. With one consumer, this array builds the consumer's batch, so changing it changes the batch. When several consumers receive messages in one spec, each consumer's batch holds only its own messages, and changing this array does not change any batch.

!!! warning "Message Buffering"

    Messages sent using the `#produce` method and directly from `Karafka.producer` are not sent to Kafka. They are buffered and accessible in a per-spec buffer in case you want to test messages production.

!!! note "Consumer Delivery"

    A message goes to the consumer you test (`consumer`, `subject(:consumer)`, or an unnamed `subject` built with `karafka.consumer_for` when `described_class` is a consumer) when its topic matches and, for `#produce_to`, its consumer group matches. Otherwise, it goes to the consumer of its topic that you built with the `karafka#consumer_for` method. Build this consumer before you produce to it, for example by referencing its `let`. When no consumer of the topic is built, the message is not delivered and is only in `karafka.produced_messages`.

    When the topic has built consumers in several consumer groups, and the consumer you test is not one of them, a message without a consumer group goes to none of them. Use `#produce_to` (see [Testing Multiple Consumer Groups on the Same Topic](#testing-multiple-consumer-groups-on-the-same-topic)).

    Without the `topic:` option, `#produce` sends the message to the topic of the consumer. When you give no `topic:` and build no consumer, `#produce` raises `Karafka::Testing::Errors::TopicNotDefinedError`.

### Testing Messages Consumption (Consumers)

This section demonstrates how to effectively test your Karafka consumers using the testing library. You will learn how to create consumer instances, send test messages, and verify that your consumers process messages correctly. The following example shows a complete test case for an InlineBatchConsumer that receives multiple messages, processes them, and logs results.

```ruby
RSpec.describe InlineBatchConsumer do
  # This will create a consumer instance with all the settings defined for the given topic
  subject(:consumer) { karafka.consumer_for('inline_batch_data') }

  let(:nr1_value) { rand }
  let(:nr2_value) { rand }
  let(:sum) { nr1_value + nr2_value }

  before do
    # Sends first message to Karafka consumer
    karafka.produce({ 'number' => nr1_value }.to_json)

    # Sends second message to Karafka consumer
    karafka.produce({ 'number' => nr2_value }.to_json, partition: 2)

    allow(Karafka.logger).to receive(:info)
  end

  it 'expects to log a proper message' do
    expect(Karafka.logger).to receive(:info).with("Sum of 2 elements equals to: #{sum}")
    consumer.consume
  end
end
```

!!! note "The First Message Sets the Consumer Partition"

    The `partition:` option of `#produce` and `#produce_to` sets the partition of the message (`message.partition`), the batch (`messages.metadata.partition`), and the consumer (`consumer.partition`). The default partition is `0`. A real consumer works on one partition, so the first message produced to a consumer sets the batch and consumer partition. Later messages with another partition keep their own `message.partition`, but they do not change the batch or consumer partition, and no error is raised. In the example above, the first message has no `partition:`, so the batch and consumer partition stay `0`, and only the second message has partition `2`. When you use several consumers in one spec, each consumer takes the partition from its own first message.

If your consumers use `producer` to produce messages, you can check its operations as well:

```ruby
RSpec.describe InlineBatchConsumer do
  subject(:consumer) { karafka.consumer_for(:inline_batch_data) }

  before { karafka.produce({ 'number' => 1 }.to_json) }

  it 'expects to produce async message to messages topic with value bigger by 1' do
    consumer.consume

    expect(karafka.produced_messages.last[:payload]).to eq({ number: 2 }.to_json)
  end
end
```

### Testing Consumers That Produce to Other Consumers

When your consumer produces messages to the topic of another consumer, build both consumers in one spec. After `consumer.consume`, the other consumer has the produced messages in `#messages`, and you can call its `#consume` to process them. The consumer can produce from inside `messages.each`.

```ruby
class OrdersConsumer < Karafka::BaseConsumer
  def consume
    messages.each do |message|
      producer.produce_sync(topic: 'orders_audit', payload: message.raw_payload)
    end
  end
end
```

```ruby
RSpec.describe OrdersConsumer do
  subject(:consumer) { karafka.consumer_for(:orders) }

  let(:audit_consumer) { karafka.consumer_for(:orders_audit) }

  before do
    # Build the target consumer before the messages are produced to its topic
    audit_consumer

    karafka.produce({ 'id' => 1 }.to_json)
  end

  it 'delivers the produced message to the audit consumer' do
    consumer.consume

    expect(audit_consumer.messages.map(&:payload)).to eq([{ 'id' => 1 }])
  end
end
```

### Testing Pausing

If your consumer calls [`#pause`](Consumer-Groups-Pausing-Seeking-and-Rate-Limiting), check the pause with the pause tracker of the consumer coordinator. The testing client accepts `#pause` and `#resume` without contacting Kafka, and the consumer still records the pause in `coordinator.pause_tracker`.

```ruby
class PausingConsumer < Karafka::BaseConsumer
  def consume
    pause(messages.last.offset, 5_000) if messages.size > 2
  end
end
```

```ruby
RSpec.describe PausingConsumer do
  subject(:consumer) { karafka.consumer_for(:pausing_topic) }

  before { 3.times { |i| karafka.produce({ 'i' => i }.to_json) } }

  it 'pauses the partition' do
    consumer.consume

    expect(consumer.coordinator.pause_tracker).to be_paused
  end

  it 'records the pause' do
    consumer.consume

    expect(karafka.pauses).to eq([{ topic: 'pausing_topic', partition: 0, offset: 2, timeout: 5_000 }])
    expect(karafka.resumes).to be_empty
  end
end
```

The testing client records each pause and resume of the current test:

- `karafka.pauses` lists the pauses, each with the `topic`, `partition`, `offset` and `timeout`.
- `karafka.resumes` lists the resumes of paused partitions, each with the `topic` and `partition`. A `#resume` call on a partition that is not paused adds no entry.

### Testing Marking as Consumed

The testing client does not store offsets. It records the `#mark_as_consumed` and `#mark_as_consumed!` marks of the current test in `karafka.marks`, each with the `topic`, `partition`, `offset` and `metadata`. `metadata` holds the offset metadata of the mark, a Karafka Pro feature: the value given to the mark or stored with [`#store_offset_metadata`](Pro-Consumer-Groups-Offset-Metadata-Storage#storing-offset-metadata-for-the-upcoming-marking). Without Pro, or when the mark has no metadata, it is `nil`.

```ruby
class MarkingConsumer < Karafka::BaseConsumer
  def consume
    messages.each { |message| mark_as_consumed(message) }
  end
end
```

```ruby
RSpec.describe MarkingConsumer do
  subject(:consumer) { karafka.consumer_for(:marking_topic) }

  before { 2.times { |i| karafka.produce({ 'i' => i }.to_json) } }

  it 'records the marks' do
    consumer.consume

    expect(karafka.marks).to eq(
      [
        { topic: 'marking_topic', partition: 0, offset: 0, metadata: nil },
        { topic: 'marking_topic', partition: 0, offset: 1, metadata: nil }
      ]
    )
  end
end
```

Marks made inside a consumer [`#transaction`](Pro-Consumer-Groups-Transactions) block go to `karafka.marks` only when the transaction commits. An aborted transaction adds no marks. Outside a transaction, a repeated mark of the offset marked last adds no entry, because the consumer skips it.

#### Testing Offset Metadata

With Karafka Pro, `karafka.offset_metadata=` sets the committed [offset metadata](Pro-Consumer-Groups-Offset-Metadata-Storage) that your consumer reads. Give it the raw value, as Kafka stores it. `#offset_metadata` passes this value through the `deserializer` of the topic, as in a real run. When you set no value, the deserializer gets `nil`, and the default deserializer then returns an empty string.

```ruby
class OrdersStatesConsumer < Karafka::BaseConsumer
  def consume
    state = offset_metadata

    return unless state

    count = state.fetch('count', 0) + messages.size

    mark_as_consumed(messages.last, { 'count' => count }.to_json)
  end
end

class KarafkaApp < Karafka::App
  setup do |config|
    # config stuff...
  end

  routes.draw do
    topic :orders_states do
      consumer OrdersStatesConsumer
      offset_metadata(deserializer: ->(raw) { raw ? JSON.parse(raw) : {} })
    end
  end
end
```

```ruby
RSpec.describe OrdersStatesConsumer do
  subject(:consumer) { karafka.consumer_for(:orders_states) }

  before { 2.times { |i| karafka.produce({ 'i' => i }.to_json) } }

  it 'continues from the committed state' do
    karafka.offset_metadata = { 'count' => 5 }.to_json

    consumer.consume

    expect(karafka.marks.last[:metadata]).to eq({ 'count' => 7 }.to_json)
  end
end
```

### Testing Messages Consumption of Routing Patterns

Since each [Routing Pattern](Pro-Routing-Patterns) has a name, you can test them like regular topics.

Give a pattern with the name `visits`:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # config stuff...
  end

  routes.draw do
    pattern :visits, /_visits/ do
      consumer VisitsConsumer
    end
  end
end
```

Reference this name when you use the `karafka.consumer_for` method:

```ruby
subject(:consumer) { karafka.consumer_for(:visits) }
```

### Testing Multiple Consumer Groups on the Same Topic

When multiple consumer groups listen to the same Kafka topic, use the `#produce_to` method to target a consumer other than the one you test. The `#produce` method gives a message no consumer group, so the message goes to the consumer you test when this consumer listens to the topic. When it does not, and you built consumers of the topic in several consumer groups, `#produce` delivers the message to none of them.

Consider the following routing configuration where two consumer groups listen to the same `events` topic:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # config stuff...
  end

  routes.draw do
    consumer_group :analytics do
      topic :events do
        consumer AnalyticsEventsConsumer
      end
    end

    consumer_group :notifications do
      topic :events do
        consumer NotificationsEventsConsumer
      end
    end
  end
end
```

To test each consumer independently, use the `#produce_to` method which sends messages directly to a specific consumer instance:

```ruby
RSpec.describe AnalyticsEventsConsumer do
  subject(:consumer) { karafka.consumer_for(:events, :analytics) }

  before do
    # Use produce_to to send messages directly to this specific consumer
    karafka.produce_to(consumer, { 'event_type' => 'page_view' }.to_json)
  end

  it 'processes analytics events' do
    expect { consumer.consume }.to change { AnalyticsRecord.count }.by(1)
  end
end

RSpec.describe NotificationsEventsConsumer do
  subject(:consumer) { karafka.consumer_for(:events, :notifications) }

  before do
    # Use produce_to to target this specific consumer
    karafka.produce_to(consumer, { 'event_type' => 'user_signup' }.to_json)
  end

  it 'sends notification for signup events' do
    expect { consumer.consume }.to change { Notification.count }.by(1)
  end
end
```

The `#produce_to` method accepts the same parameters as `#produce` for message metadata:

```ruby
karafka.produce_to(
  consumer,
  payload,
  key: 'message-key',
  partition: 0,
  headers: { 'trace-id' => '123' }
)
```

!!! note "When to Use `#produce_to`"

    Use `#produce_to` to target a consumer other than the one you test when multiple consumer groups subscribe to its topic. In other cases, the standard `#produce` method works as expected.

### Testing Parallel Segments Consumers

[Parallel Segments](Pro-Consumer-Groups-Parallel-Segments) create one consumer group per segment, so each topic of such a group is in many consumer groups. Pass the name of the segment consumer group to `#consumer_for`. With the default [`merge_key`](Pro-Consumer-Groups-Parallel-Segments#configuration-options), this name is `<group>-parallel-<segment>`. Without the group name, `#consumer_for` raises `Karafka::Testing::Errors::TopicInManyConsumerGroupsError`.

```ruby
RSpec.describe UserEventsConsumer do
  # Segment 0 of the parallel segments of the analytics consumer group
  subject(:consumer) { karafka.consumer_for(:user_events, 'analytics-parallel-0') }
end
```

This consumer also gets the messages of other segments, because `karafka-testing` does not apply Pro filters (see [Limitations](#limitations)).

### Testing Abstract and Base Consumer Classes

The `karafka-testing` helpers build consumer instances by resolving them **through your routing**. The `#consumer_for` method looks up a topic by name in `Karafka::App.routes` and then instantiates the consumer assigned to that topic. Because of this, you cannot instantiate a topic-less abstract base consumer (for example, an `ApplicationConsumer` that centralizes error handling, metrics, or validation for all your consumers) directly through the helpers. A consumer becomes testable only once it is attached to a topic.

There are two recommended ways to cover the shared logic that lives in an abstract base consumer.

#### Approach 1: Test Shared Behavior Through a Concrete Consumer (Recommended)

Since every real consumer inherits from your base class, the shared logic runs whenever any concrete consumer processes messages. Pick a representative concrete consumer and assert the shared behavior there. When the same behavior is inherited by many consumers, extract it into an RSpec shared example so you can re-use it across their specs:

```ruby
# spec/support/shared_examples/an_application_consumer.rb
RSpec.shared_examples 'an application consumer' do
  it 'wraps consumption with the shared error handling' do
    allow(ErrorTracker).to receive(:track)

    karafka.produce({ 'malformed' => true }.to_json)

    expect { consumer.consume }.not_to raise_error
    expect(ErrorTracker).to have_received(:track)
  end
end

RSpec.describe OrdersConsumer do
  subject(:consumer) { karafka.consumer_for(:orders) }

  it_behaves_like 'an application consumer'
end
```

This keeps your assertions close to how the code actually runs in production, where the base class is never used in isolation.

#### Approach 2: Route a Dedicated Test-Only Topic

When you want to exercise the base class in isolation, define a small concrete subclass that only satisfies the abstract contract (typically just an empty `#consume`) and attach it to a test-only topic in your routing. You can then build it with `#consumer_for` like any other consumer:

```ruby
# spec/support/consumers/spec_application_consumer.rb
class SpecApplicationConsumer < ApplicationConsumer
  # We only need the inherited behavior; the concrete implementation is a no-op.
  def consume; end
end
```

```ruby
class KarafkaApp < Karafka::App
  routes.draw do
    # ... your real topics

    # Test-only topic used solely to exercise ApplicationConsumer's shared logic
    topic :spec_application_consumer do
      consumer SpecApplicationConsumer
    end
  end
end
```

```ruby
RSpec.describe SpecApplicationConsumer do
  subject(:consumer) { karafka.consumer_for(:spec_application_consumer) }

  before { karafka.produce({ 'malformed' => true }.to_json) }

  it 'tracks errors coming from the shared logic' do
    allow(ErrorTracker).to receive(:track)

    consumer.consume

    expect(ErrorTracker).to have_received(:track)
  end
end
```

!!! note "Why a Topic Is Required"

    `#consumer_for` resolves consumers via `Karafka::App.routes` rather than instantiating an arbitrary class. Attaching a minimal subclass to a dedicated topic is the intended way to test base-class behavior in isolation while keeping the setup consistent with how Karafka builds consumers at runtime.

### Testing Messages Production (Producer)

When running RSpec, Karafka does not produce messages to Kafka using `Karafka.producer`, but buffers them internally.

This allows you to verify your application flow, ensuring that your logic functions as expected:

```ruby
# Example class in which there is a message production
class UsersBuilder
  def create(user_details)
    user = ::User.create!(user_details)

    Karafka.producer.produce_sync(
      topic: 'users_changes',
      payload: { user_id: user.id, type: 'user.created' },
      key: user.id.to_s
    )

    user
  end
end

RSpec.describe UsersBuilder do
  let(:created_user) { described_class.new.create(user_details) }

  before { created_user }

  it { expect(karafka.produced_messages.size).to eq(1) }
  it { expect(karafka.produced_messages.first[:topic]).to eq('users_changes') }
  it { expect(karafka.produced_messages.first[:key]).to eq(created_user.id.to_s) }
end
```

!!! note "Producing From Several Threads in One Test Is Safe"

    Code under test can produce from several threads at once, for example a consumer that hands work to a thread pool. `karafka-testing` buffers every message. Within one consumer's batch, each message gets a different offset, unless you set the offset yourself with `karafka.produce(payload, offset: 10)`.

#### Testing Transactions

When testing producer transactions in Karafka, the approach is similar to that for non-transactional message production. Within a transaction, messages you send are held rather than being placed in the buffer immediately. When the transactional block finishes successfully, these messages get moved into the buffers, ready to be produced to Kafka.

If a transaction is aborted for any reason, the messages within it will not reach the buffers. This mimics real-world behavior, where an aborted transaction prevents messages from being sent to Kafka.

Therefore, when you write tests for producer transactions in Karafka, you can:

1. Simulate the successful transaction completion and check if messages were placed into the buffers.

1. Simulate an aborted transaction and ensure that no messages reach the buffers.

This approach allows you to verify the behavior of your code within transactional boundaries, ensuring that messages are handed as expected in both successful and aborted transaction scenarios.

```ruby
class UsersBuilder
  def create_many(users_details)
    users = []

    Karafka.producer.transaction do
      user = ::User.create!(user_details)

      users << user

      Karafka.producer.produce_async(
        topic: 'users_changes',
        payload: { user_id: user.id, type: 'user.created' },
        key: user.id.to_s
      )
    end

    users
  end
end

RSpec.describe UsersBuilder do
  let(:created_users) { described_class.new.create_many([user_details, user_details]) }

  before { created_users }

  it { expect(karafka.produced_messages.size).to eq(2) }
  it { expect(karafka.produced_messages.first[:topic]).to eq('users_changes') }
  it { expect(karafka.produced_messages.first[:key]).to eq(created_users.first.id.to_s) }
end
```

### Testing Consumer Groups and Topics Structure

You can check your consumer groups and topics configuration in a spec through the `Karafka::App.routes` array. This RSpec spec checks that the `xml_data` topic from the `batched_group` consumer group uses a custom `XmlDeserializer`:

```ruby
RSpec.describe Karafka::App.routes do
  describe 'batched group' do
    let(:group) do
      Karafka::App.routes.find do |cg|
        cg.name == 'batched_group'
      end
    end

    describe 'xml_data topic' do
      let(:topic) { group.topics.find('xml_data') }

      it { expect(topic.deserializers.payload).to be_a XmlDeserializer }
    end
  end
end
```

## Setting Up Karafka Testing with Minitest

Karafka also supports Minitest.

### Installation

To integrate Karafka testing with Minitest, perform the following steps:

1. Add the required gems to your Gemfile in the `test` group:

   ```ruby
   group :test do
     gem 'karafka-testing'
     gem 'minitest'
   end
   ```

1. Run bundle install to install the new dependencies:

   ```ruby
   bundle install
   ```

1. Require the Karafka testing helpers in your test setup file:

   ```ruby
   require 'karafka/testing/minitest/helpers'
   ```

1. Include the helpers module in your test class:

   ```ruby
   include Karafka::Testing::Minitest::Helpers
   ```

**Result:**

Your Minitest environment is configured with Karafka testing capabilities. You have access to a `@karafka` object that provides five essential methods:

- `#consumer_for` - Creates a consumer instance for the desired topic.
- `#produce` - "Sends" messages to the consumer instance.
- `#produce_to` - "Sends" a message to a specific consumer instance (useful when multiple consumer groups listen to the same topic, or to send a message to a consumer other than `@consumer`).
- `#produced_messages` - Contains all messages "sent" to Kafka during test execution.
- `#consumer_messages` - Returns all messages delivered to consumers in the test. With one consumer, this array builds the consumer's batch, so changing it changes the batch. When several consumers receive messages in one test, each consumer's batch holds only its own messages, and changing this array does not change any batch.

!!! warning "Message Buffering"

    Messages sent using the `#produce` method and directly from `Karafka.producer` will not be sent to Kafka. They will be buffered and accessible in a per-spec buffer if you want to test message production.

!!! info "Consumer Testing Behavior"

    A message goes to `@consumer` when its topic matches and, for `#produce_to`, its consumer group matches. Otherwise, it goes to the consumer of its topic that you built with the `@karafka.consumer_for` method. `#consumer_for` sets `@consumer` to the last consumer it builds, so build the consumer you test last. When the topic has built consumers in several consumer groups, and `@consumer` is not one of them, a message without a consumer group goes to none of them. Use `#produce_to`.

    Without the `topic:` option, `#produce` sends the message to the topic of the consumer. When you give no `topic:` and build no consumer, `#produce` raises `Karafka::Testing::Errors::TopicNotDefinedError`.

### Testing Messages Consumption (Consumers) - Minitest

The following example shows a test case for an inline batch consumer that processes numeric data:

```ruby
class InlineBatchConsumerTest < ActiveSupport::TestCase
  include Karafka::Testing::Minitest::Helpers

  def setup
    @nr1_value = rand
    @nr2_value = rand
    @sum = @nr1_value + @nr2_value

    @consumer = @karafka.consumer_for('inline_batch_data')
  end

  test 'it logs a proper message' do
    # Sends first message to Karafka consumer
    @karafka.produce({ 'number' => @nr1_value }.to_json)

    # Sends second message to Karafka consumer
    @karafka.produce({ 'number' => @nr2_value }.to_json, partition: 2)

    logged_message = nil
    Karafka.logger.stub(:info, ->(msg) { logged_message = msg }) do
      @consumer.consume
    end

    assert_equal "Sum of 2 elements equals to: #{@sum}", logged_message
  end
end
```

!!! note "The First Message Sets the Consumer Partition"

    The `partition:` option of `#produce` and `#produce_to` sets the partition of the message (`message.partition`), the batch (`messages.metadata.partition`), and the consumer (`@consumer.partition`). The default partition is `0`. A real consumer works on one partition, so the first message produced to a consumer sets the batch and consumer partition. Later messages with another partition keep their own `message.partition`, but they do not change the batch or consumer partition, and no error is raised. In the example above, the first message has no `partition:`, so the batch and consumer partition stay `0`, and only the second message has partition `2`. When you use several consumers in one test, each consumer takes the partition from its own first message.

If your consumers use `producer` to produce messages, you can check its operations as well:

```ruby
test 'it produces async message to messages topic with value bigger by 1' do
  @karafka.produce({ 'number' => 1 }.to_json)
  @consumer.consume

  assert_equal({ number: 2 }.to_json, @karafka.produced_messages.last[:payload])
end
```

### Testing Consumers That Produce to Other Consumers - Minitest

Build the other consumer first and the consumer you test last, as in [Testing Consumers That Produce to Other Consumers](#testing-consumers-that-produce-to-other-consumers) for RSpec. The example uses the `OrdersConsumer` from that section.

```ruby
class OrdersConsumerTest < ActiveSupport::TestCase
  include Karafka::Testing::Minitest::Helpers

  def setup
    @audit_consumer = @karafka.consumer_for(:orders_audit)
    # Built last, so @consumer references this consumer
    @consumer = @karafka.consumer_for(:orders)
  end

  test 'it delivers the produced message to the audit consumer' do
    @karafka.produce({ 'id' => 1 }.to_json)

    @consumer.consume

    assert_equal [{ 'id' => 1 }], @audit_consumer.messages.map(&:payload)
  end
end
```

### Testing Pausing - Minitest

Check a [`#pause`](Consumer-Groups-Pausing-Seeking-and-Rate-Limiting) call through `@consumer.coordinator.pause_tracker`, and the recorded pauses and resumes through `@karafka.pauses` and `@karafka.resumes`, as in [Testing Pausing](#testing-pausing) for RSpec. The example uses the `PausingConsumer` from that section.

```ruby
class PausingConsumerTest < ActiveSupport::TestCase
  include Karafka::Testing::Minitest::Helpers

  def setup
    @consumer = @karafka.consumer_for(:pausing_topic)
  end

  test 'it pauses the partition' do
    3.times { |i| @karafka.produce({ 'i' => i }.to_json) }

    @consumer.consume

    assert_predicate @consumer.coordinator.pause_tracker, :paused?
  end

  test 'it records the pause' do
    3.times { |i| @karafka.produce({ 'i' => i }.to_json) }

    @consumer.consume

    assert_equal [{ topic: 'pausing_topic', partition: 0, offset: 2, timeout: 5_000 }], @karafka.pauses
    assert_empty @karafka.resumes
  end
end
```

### Testing Marking as Consumed - Minitest

Check the recorded marks through `@karafka.marks` and set the committed offset metadata (Pro) with `@karafka.offset_metadata =`, as in [Testing Marking as Consumed](#testing-marking-as-consumed) for RSpec. The example uses the `OrdersStatesConsumer` from that section.

```ruby
class OrdersStatesConsumerTest < ActiveSupport::TestCase
  include Karafka::Testing::Minitest::Helpers

  def setup
    @consumer = @karafka.consumer_for(:orders_states)
  end

  test 'it continues from the committed state' do
    2.times { |i| @karafka.produce({ 'i' => i }.to_json) }
    @karafka.offset_metadata = { 'count' => 5 }.to_json

    @consumer.consume

    assert_equal(
      [{ topic: 'orders_states', partition: 0, offset: 1, metadata: { 'count' => 7 }.to_json }],
      @karafka.marks
    )
  end
end
```

### Testing Multiple Consumer Groups on the Same Topic - Minitest

When multiple consumer groups listen to the same Kafka topic, use the `#produce_to` method to target a consumer other than `@consumer`, as in [Testing Multiple Consumer Groups on the Same Topic](#testing-multiple-consumer-groups-on-the-same-topic) for RSpec:

```ruby
class AnalyticsEventsConsumerTest < ActiveSupport::TestCase
  include Karafka::Testing::Minitest::Helpers

  def setup
    @consumer = @karafka.consumer_for(:events, :analytics)
  end

  test 'processes analytics events' do
    @karafka.produce_to(@consumer, { 'event_type' => 'page_view' }.to_json)

    assert_difference 'AnalyticsRecord.count', 1 do
      @consumer.consume
    end
  end
end

class NotificationsEventsConsumerTest < ActiveSupport::TestCase
  include Karafka::Testing::Minitest::Helpers

  def setup
    @consumer = @karafka.consumer_for(:events, :notifications)
  end

  test 'sends notification for signup events' do
    @karafka.produce_to(@consumer, { 'event_type' => 'user_signup' }.to_json)

    assert_difference 'Notification.count', 1 do
      @consumer.consume
    end
  end
end
```

The `#produce_to` method accepts the same parameters as `#produce` for message metadata:

```ruby
@karafka.produce_to(
  @consumer,
  payload,
  key: 'message-key',
  partition: 0,
  headers: { 'trace-id' => '123' }
)
```

!!! note "Testing Abstract Consumers With Minitest"

    The same approach described in the [Testing Abstract and Base Consumer Classes](#testing-abstract-and-base-consumer-classes) section applies to Minitest. Because `#consumer_for` resolves consumers through your routing, cover the shared logic through a concrete consumer or route a dedicated test-only topic to a minimal subclass of your base consumer.

### Testing Messages Production (Producer)

When running Minitest, Karafka does not produce messages to Kafka using `Karafka.producer`, but buffers them internally.

This allows you to review your application flow, ensuring your logic functions as intended:

```ruby
class UsersBuilderTest < ActiveSupport::TestCase
  include Karafka::Testing::Minitest::Helpers

  def setup
    @user_details = { name: 'John Doe', email: 'john.doe@example.com' }
    @created_user = UsersBuilder.new.create(@user_details)
  end

  test 'should produce messages' do
    assert_equal 1, @karafka.produced_messages.size
    assert_equal 'users_changes', @karafka.produced_messages.first[:topic]
    assert_equal @created_user.id.to_s, @karafka.produced_messages.first[:key]
  end
end
```

!!! note "Producing From Several Threads in One Test Is Safe"

    Code under test can produce from several threads at once, for example a consumer that hands work to a thread pool. `karafka-testing` buffers every message. Within one consumer's batch, each message gets a different offset, unless you set the offset yourself with `@karafka.produce(payload, offset: 10)`.

!!! note "Minitest Transaction Testing Mirrors RSpec"

    If you are seeking guidance on testing transactions with Minitest, consult the RSpec transactions testing documentation, as the testing methods are similar for both.

## Limitations

`karafka-testing` primarily aims to eliminate the complexities and overhead of connecting to an actual Kafka cluster, starting consumers, and managing producers during testing. This approach significantly reduces the setup time and resources needed for testing Kafka-related functionalities.

However, keep in mind the following limitations of `karafka-testing`:

1. **No Real Kafka Interactions**: While `karafka-testing` effectively mocks the Kafka interactions, it does not replicate the behavior of a real Kafka cluster. As a result, certain edge cases and Kafka-specific behaviors may not be accurately represented in your tests.

1. **No Admin API Testing**: The `karafka-testing` library does not support testing of Kafka Admin API functionalities. If your application relies on Admin API operations, such as topic management or cluster metadata retrieval, you must perform these tests against a real Kafka cluster.

1. **No Web UI Interactions**: Any web UI interactions that might rely on actual Kafka data or state cannot be tested using `karafka-testing`. This limitation means that the end-to-end UI component testing will still require a live Kafka setup.

1. **Transactional Testing**: While `karafka-testing` supports transactional message production, it may not fully capture all the intricacies of Kafka transactions in a real cluster environment. It is important to be mindful of potential discrepancies between mocked transactions and their real-world counterparts.

1. **Batch Size Ignored**: The `karafka-testing` library does not respect the `max_messages` setting configured for topics in the `karafka.rb` routes. It simply accumulates and consumes all messages sent to it during testing, bypassing the actual fetching engine of Karafka. This means that batch processing behavior may not be accurately reflected in your tests, as the library will consume all messages produced regardless of the configured batch size.

1. **Pro Filters Not Applied**: `karafka-testing` does not run the filters of a topic. This covers the [Filtering API](Pro-Consumer-Groups-Filtering-API) and the features built on it. These are [Delayed Topics](Pro-Consumer-Groups-Delayed-Topics) (`delay_by`), [Expiring Messages](Pro-Consumer-Groups-Expiring-Messages) (`expire_in`), [Rate Limiting](Pro-Consumer-Groups-Rate-Limiting) (`throttle`), [Parallel Segments](Pro-Consumer-Groups-Parallel-Segments), and [Enhanced Inline Insights](Pro-Consumer-Groups-Enhanced-Inline-Insights) with `required: true`. The consumer gets every message you produce to it, also the messages that a real run delays, drops, or gives to another segment. You cannot test the filter or segment logic through the `karafka-testing` helpers.

## See Also

- [Active Job](Consumer-Groups-Active-Job) - Testing Active Job integration with Karafka
- [Enhanced Active Job](Pro-Consumer-Groups-Enhanced-Active-Job) - Testing ordered and scheduled Active Jobs
- [Dead Letter Queue](Consumer-Groups-Dead-Letter-Queue) - Testing DLQ behavior and error handling
- [Virtual Partitions](Pro-Consumer-Groups-Virtual-Partitions) - Testing consumers with parallel processing
- [Deserialization](Consumer-Groups-Deserialization) - Testing custom deserializers and routing awareness

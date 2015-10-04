## Technical review of TreeDelta

#### TreeDelta::Intermediate class break up

Splitting TreeDelta::Intermediate class into multiple classes is necessary because of the current size and the fact that the class does too much. For example each command can be separate class like `Command::Attach`. Each of the new object will have common interface - `build()` method that will actually execute the command on the nodes. The object will be initialized with moves that have to be performed. Common private method helpers can be extracted to a module - `MoveHelpers`.

```
class TreeDelta::Intermediate
  include MoveHelpers

  attr_reader :from, :to

  def initialize(from:, to:)
    @from, @to = from, to
  end

  ...

  def attaches
    Enumerator.new do |y|
      moves.each do |node|
        unless previous_root?(node)
          y.yield TreeDelta::Operation.new(
          type:     :attach,
          identity: node.identity,
          parent:   parent_identity(node),
          position: position(node)
          )
        end
      end
    end
  end
  ...
end
```
```
class TreeDelta::Intermediate
  include MoveHelpers
  ...
  def attaches
    Command::Attach.new(moves).build
  end
  ...
end

module Command
  class Attach
    include MoveHelpers

    attr_reader :nodes

    def initialize(nodes)
      @nodes = nodes
    end

    def build
      Enumerator.new do |y|
        nodes.each do |node|
          unless root?(node)
            y.yield TreeDelta::Operation.new(
            type:     :attach,
            identity: node.identity,
            parent:   parent_identity(node),
            position: position(node)
            )
          end
        end
      end
    end
  end
end

module MoveHelpers
  def position(node)
    node.parent ? node.parent.children.index(node) : 0
  end

  def parent_identity(node)
    node && node.parent ? node.parent.identity : nil
  end

  def moves
    @moves ||= parent_changes + normalised_position_changes
  end

  def root?(to_node)
    !to_node.parent
  end
end
```
Instead of just relying on common interface inheritance can be used to dry up and enforce the implementation of the common interface.
```
class Command::Base
  def initialize(from:, to:)
    @from, @to = from, to
  end

  def build
    raise Command::MethodNotImplemented
  end

  class MethodNotImplemented < StandardError
  end
end

class Command::Attach < Command::Base
  def build
    ...
  end
end

```

### Iteration improvement in sort method of Sorter class

Converting procedural implementation of sort with `each` to a functional implementation
with `map`
* old code
```
  sorted_array = []

  enumerator.each do |object|
     element = array.detect { |e| e.identity == object.identity }
    sorted_array << element if element
  end
```
* new code
```
  sorted_array = enumerator.map do |object|
    element = array.detect { |e| e.identity == object.identity }
    element if element
  end.compact
```

### DRY UP generation of the commands in TreeDelta class

Convert to trivial definitions of all command generations to single block by
leveraging `define_method`
* old code
```
def creates
  intermediate.creates
end
```
* new code
```
  %w(creates updates deletes detaches attaches).each do |method|
    define_method(method) do
      intermediate.send(method)
    end
  end
```

### Improve style of specs

Improve style of the specs. The most important rule in writing tests is that
they have to be clear and easy to read. Declarative style is also recommended.
Good way of accomplishing this is the usage of `let` blocks
* old code
```
expect(operations.to_a).to eq [
  TreeDelta::Operation.new(
    type: :delete,
    identity: 'b'
  ),
  TreeDelta::Operation.new(
    type: :create,
    identity: 'h',
    parent: 'a',
    position: 0
  )
]
```
* new code
```
  let(:ascii_operations) {  
     [
      TreeDelta::Operation.new(
        type: :delete,
        identity: 'b'
      ),
      TreeDelta::Operation.new(
        type: :create,
        identity: 'h',
        parent: 'a',
        position: 0
      )
    ]
  }

  expect(operations.to_a).to eq ascii_operations
```
### Simplify method calls with Maybe monad

Checking if object is null can be tedious when calling a method can be ugly and
tedious. Maybe monad is a good way to avoid that:

* old code
```
def parent_identity(node)
  node && node.parent ? node.parent.identity : nil
end
```
* new code
```
def parent_identity(node)
  Maybe(Maybe(node).parent).identity
end
```

Maybe monad can be used by installing `naught` gem.

Note: Usually chaining lots of methods is a code smell because usually the same
code can violates Law of Demeter. In this case this can be avoided by delegating
the fetching of parent identity to special object. However in this case that'll be
an overkill. That's way Maybe monad is welcome tool of improving the same call.

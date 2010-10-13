#Usage Example

##The problem
Store records(tuples), describing user accounts for apples exchange.
We need to store four values per record: user id, email, name and apples count.
It is nice to have ability to find record not only by user id but also by user email.

##Server configuration

First of all we're need tarantool_silverbox running with the following configuration

```cfg

primary_port = 15013
admin_port = 4321
log_level = 3
slab_alloc_arena = 0.1

namespace[1].enabled = 1
namespace[1].index[0].type = "NUM"
namespace[1].index[0].key_fields[0].fieldno = 0

namespace[1].index[1].type = "STR"
namespace[1].index[1].key_fields[0].fieldno = 1

```

that is: system is configured to use no more than 0.1GB of memory for data storage, namespace 1 is enabled and two indeces on it are configured. First one over u32 keys and second one over string keys.

##Interface

We will use ruby client library located in mod/silverbox/client/ruby (currently on unstable branch)

Instead of reffering values by index we are define simple wrapper which will convert tuples to hashes.

```ruby

require 'silverbox'

class UserBox < SilverBox
  def initialize(host)
    super(host, :namespace => 1)
  end

  def insert(user)
    case user
    when Hash then super [user[:uid], user[:email], user[:name], user[:apples_count]]
    when Array then super user
    else fail "don't know what to do with #{user.class}"
    end
  end

  def update_fields(key, *ops)
    mapping = {:uid => 0, :email => 1, :name => 2, :apples_count => 3}
    ops.map do |op|
      op[0] = mapping[op[0]] if op.is_a? Array
    end

    super key, *ops
  end

  def unpack_tuple!(data)
    tuple = super data
    { :uid => tuple[0].unpack(?L)[0],
      :email => tuple[1],
      :name => tuple[2],
      :apples_count => tuple[3].unpack(?L)[0]
    }
  end
end

```


## sample irb session

###Connect to the server

```ruby

>> require 'userbox'
=> true
>> b = UserBox.new 'localhost:15013'
=> #<UserBox:0x870fd48 @namespace=1, @end_point=["localhost", 15013], @sock=#<TCPSocket:0x870f85c>

```

###Insert sample accounts

```ruby

>> b.insert :uid => 1, :email => 'pupkin@mail.ru', :name => 'Vasya', :apples_count => 1
=> 1
>> b.insert :uid => 2, :email => 'masha@mail.ru', :name => 'Masha', :apples_count => 0
=> 1
>> b.insert :uid => 3, :email => 'petya@mail.ru', :name => 'Petya', :apples_count => 3
=> 1

```

### Perform selects

```ruby

>> b.select 1
=> [{:uid=>1, :email=>"pupkin@mail.ru", :name=>"Vasya", :apples_count=>1}]
>> b.select 1,2,3
=> [{:uid=>1, :email=>"pupkin@mail.ru", :name=>"Vasya", :apples_count=>1}, {:uid=>2, :email=>"masha@mail.ru", :name=>"Masha", :apples_count=>0}, {:uid=>3, :email=>"petya@mail.ru", :name=>"Petya", :apples_count=>3}]

```

it is possible to retrieve records by email using second index

```ruby

>> b.select 'pupkin@mail.ru', 'petya@mail.ru', :index => 1
=> [{:uid=>1, :email=>"pupkin@mail.ru", :name=>"Vasya", :apples_count=>1}, {:uid=>3, :email=>"petya@mail.ru", :name=>"Petya", :apples_count=>3}]

```

## Delete

```ruby

>> b.delete 2
=> 1

```

## Update values

```ruby 

>> b.update_fields 1, [:apples_count, :add, 2 ]
=> 1
>> b.select 1
=> [{:uid=>1, :email=>"pupkin@mail.ru", :name=>"Vasya", :apples_count=>3}]

```

It is possible to do several updates in a single atomic command

```ruby

>> b.update_fields 3, [:apples_count, :add, 10], [:name, :set, "foobar"]
=> 1
>> b.select 3
=> [{:uid=>3, :email=>"petya@mail.ru", :name=>"foobar", :apples_count=>13}]

```
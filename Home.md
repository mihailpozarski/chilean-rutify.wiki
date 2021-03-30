# Chilean::Rutify
Chilean Rutify is a Rails gem that makes rut validations and manipulation easy

## Installation
Add this line to your application's Gemfile:

```bash
gem 'chilean-rutify'
```

And then execute:

```bash
bundle install
```

Or install it yourself as:

```bash
gem install chilean-rutify
```

## Usage
You can use the available utility methods directly form the module:

```ruby
    # using an example rut '36.408.368-8'
    rut = '36408368-8'
    Chilean::Rutify.normalize_rut(rut)
    # => "364083688"
    Chilean::Rutify.format_rut(rut)
    # => ""36.408.368-8"
    Chilean::Rutify.valid_rut?(rut)
    # => true
    Chilean::Rutify.valid_rut_verifier?(rut)
    # => true
    rut = "36408368"
    Chilean::Rutify.get_verifier(rut)
    # => "8"
```
You can also use the available validator as any other custom Rails validator:

```ruby
class Person < ActiveRecord::Base
    validates :rut, presence: true, rut: true
end
```

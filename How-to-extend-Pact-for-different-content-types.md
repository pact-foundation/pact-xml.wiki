## 1. Make a differ

This must return a structure representing the differences between the expected and the actual content.

eg. The existing Pact (https://github.com/bethesque/pact-support/blob/master/lib/pact/shared/json_differ.rb)[JSON Differ] and the bare bones of the (https://github.com/bethesque/pact-xml/blob/master/lib/pact/xml/differ.rb)[XML Differ here]

## 2. Make a diff formatter

This should accept the diff created by the differ, and turn it into a string in a human readable format.

## 3. Configure the matching with the differ and formatter

```ruby
require 'pact'
require 'pact/xml'

Pact.configure do | config |

    # Maybe do this automatically?
    config.register_body_differ /xml/, Pact::XML::Differ
    config.register_diff_formatter /xml/, Pact::XML::DiffFormatter

end
```

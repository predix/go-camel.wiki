## Attendees: #Atul, #Cem, #Sabith, #Vipul

## Topic:
* MVP scope
* Project Structure
* Core concept

### MVP Scope:
[Message channel](http://camel.apache.org/message-channel.html) pattern with file and console component.

Pseudo code:

```
Context c = newContext()
Core core = newCamelCore(c)
File f = newFile("file://foo.txt")
Console c = newConsole()

RouterBuilder br = newRouterBuilder(from(f).to(c))
core.add(br)
core.run()
```

### Project structure:

```
- go-camel
  - core
  - components
    - file
    - ...
  - docs
  - examples
```

### Core concept from apache camel:

* Processor
* Exchange & Exchange Patterns
* Message
* Endpoint
* Route
* RouteBuilder
* Context
 
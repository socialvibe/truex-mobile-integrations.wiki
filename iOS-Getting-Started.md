## Getting Started

The first step is to fetch the latest version of the TruexAdRenderer. The easiest way to add the TruexAdRenderer is via Cocoapod. The renderer will be maintained and distributed on Github.


### Adding the Renderer
We use Cocoapod as the dependency manager for TruexAdRenderer. One should follow the [Adding TruexAdRenderer to Your Project][adding-tar] session to
1. Add the necessary sources
1. List `TruexAdRenderer-iOS` as dependency
```
source 'https://github.com/socialvibe/cocoapod-specs.git'

target 'your-app' do
    pod 'TruexAdRenderer-iOS', '3.2'
end
```
An example of what a TruexAdRenderer enabled Podfile could look like: [Podfile for our reference app][reference-pod]


### Starting the Renderer
Before you jump in and call the init function, you will need to 
1. Implement at least those non-optional delegates listed in session [TruexAdRendererDelegate Methods -- Main Flow][delegates]
1. Understand the [Product Flows][product-flows] 
1. And call our [init] and [start] function


## Next Steps


### Integration Example

Here is a [reference application][ios-ref-app] that outlines how to use TruexAdRenderer in your application.

### Integration Documentation

The [TruexAdRenderer documentation][docs] outlines how to use the TruexAdRenderer. Included within the documentation is a description of the public API for the TruexAdRenderer as well as a description of the event flow.

[ios-ref-app]: https://github.com/socialvibe/truex-ios-mobile-reference-app
[reference-pod]: https://github.com/socialvibe/truex-ios-mobile-reference-app/blob/main/Podfile

[docs]: https://github.com/socialvibe/truex-mobile-integrations/blob/master/iOS-DOCS.md

[adding-tar]: https://github.com/socialvibe/truex-mobile-integrations/blob/master/iOS-DOCS.md#adding-truexadrenderer-to-your-project
[delegates]: https://github.com/socialvibe/truex-mobile-integrations/blob/master/iOS-DOCS.md#truexadrendererdelegate-methods----main-flow
[product-flows]: https://github.com/socialvibe/truex-mobile-integrations/blob/master/iOS-DOCS.md#product-flows
[init]: https://github.com/socialvibe/truex-mobile-integrations/blob/master/iOS-DOCS.md#initwithurl
[start]: https://github.com/socialvibe/truex-mobile-integrations/blob/master/iOS-DOCS.md#start
# Console Refactor
## General Points
- Lots of repeated code, lets try to stick to DRY principles as much as possible.

- We need to ensure that there is no http requests in controllers
    - Ideally no business logic either
    - Simply data transformations to/from services

- The ui-router 'resolve' function should only be used for service calls that must
complete before a page is loaded. No business logic should be present here.

## New Services Required
Detailed [here](https://github.com/infinispan/infinispan-management-console/wiki/New-Services-Required).

## Dependencies
- Many of our dependencies are severely out of date
- We need to ensure that we stay on top of this as much as possible to avoid complications

#### Angular ui bootstrap upgrade
- We need to upgrade this from 0.x to 2.0
- There are a few features deprecated, such as $modal,
    - These changes are trivial (already done locally)
    - However some issues with screen layouts that need fixing.

## Transition to TypeScript and Angular 2.0
Currently Angular 2.0 is still in Beta, however we will eventually have to
transition to it. As we are conducting a significant refactor of the console services,
now is an ideal opportunity to start this transition. Angular 1.5.x introduces
many new features which aid with said transition, in particular the use of components [1-4]
instead of directives and support for ES6 class based services. Going forward
we should make use of these new features and avoid directives etc that are 100%
not compatible with 2.0.

I propose that we transition to a TypeScript[5] based system. The advantages are as
follows:
- Foundation of Angular 2.x
- Provides static typing:
    - Bugs can be caught at compile time
    - Reduces code required to determine object type
    - Improved ide integration (WebStorm)

- Utilise modules to reduce code repetition
- TypeScript is fully compatible with out existing code as it is a superset of ES6

The downsides are that our build system will have to be re-worked slightly to
incorporate a transpiler. I have been looking into this and it seems like the best
solution is to utilise JSPM[6-8] for module loading and Typescript transpiling alongside
gulp. I am going to create a POC to demonstrate how this will work.

# References
- [1] https://docs.angularjs.org/guide/component
- [2] http://teropa.info/blog/2015/10/18/refactoring-angular-apps-to-components.html
- [3] https://github.com/ryanemerson/infinispan-management-console/commit/4bae6a43d78aa9c38322d2a25f22abb73a039e63
- [4] http://teropa.info/blog/2015/10/18/refactoring-angular-apps-to-components.html
- [5] https://hstefanski.wordpress.com/2015/07/22/converting-an-angular-app-to-typescript/
- [6] http://jspm.io/
- [7] http://blog.scottlogic.com/2016/03/03/modularizing-client-side-dependencies-with-jspm.html
- [8] https://medium.com/points-san-francisco/how-jspm-system-js-and-gulp-simplified-our-build-pipeline-5e72be756127#.mdfao6gbv

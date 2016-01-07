## Discussion

As of January, 2016 there is a standard tech stack at GetHuman based on Pancakes, but there are also a number of other projects which use different standards and technologies. Much of this is by design as we try out the next generation of JavaScript tech. The purpose of this page is to identify all the different possibilities for GetHuman 3.0 standards that will be used across the board. Around April of 2016 once our new apps (i.e. Radar and G) are in production, we make decisions as a team. But before then, we should start tracking everything and add/update this wiki as we go.

#### Front-end Web Framework

* Angular 2
* React
* Angular 2 + React

At first I was thinking we would eventually consolidate to one or the other, but the more I think about it, the more I wonder if we can't figure out a good way to use both. After all, if you think about it, outside components which most definitely have framework-specific deps (i.e. JSX for React vs Angular 2 decorators), isn't everything just JS (ex. you can use Redux with Angular 2 and you can use the Angular 2 DI with React)? The idea would be to potentially build everything outside the component objects in the same exact way but then have each app could either use Angular 2 or React. While I am sure we could make this work, the two things to consider would be whether we can come up with common standards for everything outside components and what would happen in situations where one app wants to use another app (ex. on the contact site, we want to show the G widget).

#### Back-end Framework

* Hapi
* Koa
* Express

I am pretty happy with Hapi. Our dependency here is really thin, so changing to something else would be extremely easy.

#### Mobile Framework

* React Native
* Nativescript
* Ionic 2

Like the web frameworks, this could potentially be an area where we want to allow different apps to use different frameworks. I don't know enough about any of these to decide right now. Part of me wants to do Radar mobile in Nativescript and next gen Backstage mobile in Ionic 2 just to have a good comparison, but we'll see.

#### Transpiler

* TypeScript
* Babel

Babel is clearly the best transpiler, but this is really more of a question of whether or not we want to use TypeScript. I can easily make the argument on either side of this, so I think it will help to compare G vs Radar when they are in production.

#### Build and Deploy

* Chef
* Docker

We use Chef now, but are considering moving to Docker. I am interested in Docker because it will make our dev environments more consistent (with each other and with prod), will make it easier to shift between different cloud providers in order to optimize costs and uptime, and it gets us out of writing Ruby code.

#### CI

* Drone
* Codeship

#### Hosting

* AWS
* Google Cloud

Assuming we eventually move to docker, we should be able to switch between hosting environments pretty easily.

#### Database

* MongoDB
* RethinkDB

I have heard some good things about Rethink but have not tried it out yet. Mongo has been pretty good for us so far. We could make a change here, but this is probably much lower on the list of refactorings than everything else.

#### Testing

* Mocha w Chai vs Jasmine
* [Ava](https://github.com/sindresorhus/ava)
* Karma?

These options are not mutually exclusive. We should come up with a strong set of standards for the testing stack. Check out [Gleb's thoughts](https://glebbahmutov.com/blog/picking-javascript-testing-framework/). 

#### Build Tooling

* Gulp
* npm + webpack

Basically, the trend now is to avoid using Gulp and just have most build scripts through simple npm scripts.

## Other Topics

There are a number of areas where we don't need a standard across the organization, but it would be good for us to look at possibilities and discuss such as:

* Immutability vs Reactivity - More than likely we will end up treating certain things in an immutable way and other things more reactive, but it will be good to discuss this in depth. For example, I have seen different implementations of Redux with a slant toward more of each of these.

## Standards

As we make decisions, we can move things from the possibilities above down here to the standards. These standards below can be changed, but it is what we will most likely use moving forward.

* JavaScript - The area of least discussion needed. GetHuman <3 JS.
* Webpack - It seems like we are all fans and JSPM doesn't really provide any extra benefits.
* Angular 2 DI - I am a huge fan of pure functional programming (and we will use the principles wherever possible), but I just honestly don't know how you could create a good full stack JS app without DI unless you duplicate a lot of code all over the place. We can open this up for discussion if alternatives are identified.
* Firebase - I sort of like the model we have in place for G with Firebase just being used to notify the client there has been an update. Unless we want to change this approach, Firebase is probably the best solution for us moving forward.
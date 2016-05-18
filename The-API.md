Saibaba Vinayakaya Namaha!
------- ------------------

`wise-sayings` is designed to be an [npm package(module)](https://www.npmjs.com/package/wise-sayings) that a user can install and use accordingly.

#### API Description

At the moment, the API specification is pretty simple. 

```gerkhin
Given a collection of wise sayings, 
the api should be able to return `all` sayings
the api should be able to return a `random` saying
```

This may later grow as need be.

#### What does the API return?

Since the API works on a collection of items, it either returns a list of wise-sayings (an array) or a single random item (an object).

#### API 

|method|returns|
|------|-------|
|all|an array of wise-sayings|
|random|a random wise-saying|

#### Usage

In a consuming node app/module, the usage may be something like

```js

var wiseSayings = require('wise-sayings');

console.log(wiseSayings.all());
console.log(wiseSayings.random());
```

#### Interact with the API

On npm, there's a reference to a cool site [TonicDev](https://tonicdev.com/npm/wise-sayings) to interact with the module using a browser. A sort of a playground, if you will. 

The specifics of the data structure of the wise-saying is described in the [model section](Model)

#### Similar APIs

This API is nothing new. Its a common use case to have such an API. Below are a couple of other APIs that have the same structure.

https://github.com/sindresorhus/awesome-nodejs#weird

|npm|GitHub|
|---|------|
|[superheroes](https://www.npmjs.com/package/superheroes)|https://github.com/sindresorhus/superheroes|
|[supervillains](https://www.npmjs.com/package/supervillains)|https://github.com/sindresorhus/supervillains|


#### Nicely Played, Mister

[npm-expansions](https://github.com/npm/npm-expansions) at the top of the [npmjs](https://www.npmjs.com/package/npm-expansions) site randomly generates a `What is n-p-m?` message. 

Maybe, it uses a similar API? I would assume so!

#### What the commit???

Access [whatthecommit](http://whatthecommit.com/) and just refresh for funny commit messages. You or your team has probably written some of those. 


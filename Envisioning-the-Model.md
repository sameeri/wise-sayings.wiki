Saibaba  Vinayakaya Namaha!
-------  ------------------

#### Initial Model

Since our wise-sayings idea originated from the [walls](https://github.com/sameeri/wise-sayings/blob/master/assets/wall%20pictures/IMG_0145.JPG), we can mimic that structure.

```json
{
 "principle": "Choose Descriptive and Unambiguous names",
 "description": "Names have to reflect what something stands for; its concept. Names have to be precise and spelled out entirely."
}
```

And keep it at that.

We could also probably add an `abbreviated` field, as can be observed for both the [`Single Responsibility Principle(SRP)`](https://github.com/sameeri/wise-sayings/blob/master/assets/wall%20pictures/IMG_0133.JPG) 

```json
{
 "principle": "Single Responsibility Principle",
 "description": "A class should have one, and only one, reason to change.",
 "abbreviated": "SRP"
}
```
and the ['Keep it Simple, Stupid(KISS)`]((https://github.com/sameeri/wise-sayings/blob/master/assets/wall%20pictures/IMG_0143.JPG)) principles.

```json
{
 "principle": "Keep it Simple, Stupid",
 "description": "Simple is always better. ",
 "abbreviated": "KISS"
}
```

#### Thinking of a more generic model

People might immediately point out "You are violating [YAGNI]()". Well, maybe. But it is always good to think a little ahead of how something could be used and how to make it a little generic, in my opinion. Also that depends on the [motivation](https://github.com/sameeri/wise-sayings/wiki/About#motivation) and the reason for the library that we want to implement.

Some questions initially triggered off when i was [thinking about the name](https://github.com/sameeri/wise-sayings/wiki/About#the-hunt-for-a-name).

* What is a wise-saying? 
* Are these software principles only? 
* Can we think of a generic model that people can just add wise-sayings of a different kind?
* Can these be quotes by famous people?
* Can these principles be categorized into sets. Maybe some of the related to `code` or `build` or whatever, so we can tag them?

All these led me to the [whiteboard](), with the result being this generic structure.

```json
{

}
```

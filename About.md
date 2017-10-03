# Design Operations

Operations are soul of a well run project or product team. They enable the workforce to produce artifacts far greater than the sum of its parts. The more we reflect on how and where we can improve in this rapidly changing environment, the better prepared we'll be to adapt to that change.

## Why DesOps?

Operations in software projects could be described as a set of blueprints. Those blueprints provide us with a core set of tenets that guide our day-to-day processes.

At most organizations, design is intentionally separated from development, with their own guidelines and practices. This could be described as trying to force a square peg through a round hole, except it has be made to fit. In order to do that we have to slowly shave away at the hole until it's big enough to fit a square peg. Many meetings and iterations later, the square peg and the round hole might have compromised, making the solution more balanced for both parties.

This journey is quite inefficient, but we can do better by applying the principles learned from DevOps and The Twelve Factor App <sup>[4]</sup>

### Learning from DevOps
DevOps is a software engineering practice that aims at unifying software development (Dev) and software operation (Ops) <sup>[1]</sup>. Should we aim to unify software design and software operations as well? This effort intends to test and refine that model, but the short answer is undoubtedly **yes**.


#### Goals of DevOps <sup>[2]</sup>

1. Improved deployment frequency;
2. Faster time to market;
3. Lower failure rate of new releases;
4. Shortened lead time between fixes;
5. Better failure recovery

##### Deployment Frequency & Speed

Test and validate new features and get them into the hands of users sooner, so that the iteration process can work out any unwanted side-effects. This generally lends itself to higher quality and better tested software.

##### Fail Fast and Fail Hard

Using the tools and methods provided by DevOps makes failing less painful, because there are processes in place to resolve issues in a very systemic way. This enables teams to more efficiently solve the task at hand.

Failure is fundamental to the solution, whatever it may be.

## The Problem

In software delivery, design is generally the least integrated in the development life cycle. At a lot of organizations, design is not only physically separate from development, but operationally as well. This creates communication impediments, rework / churn due to misunderstood requirements, missed opportunities for better cross-team solutions, lack of dogfooding <sup>[3]</sup>.

The best teams rely on one another to succeed, not a middle-man to herd them together.


### Wagile and the Handoff

Waterfall before agile. This manifests differently depending on the organization, but silos and hand-offs play a big role. This is not inherently a bad process, but it can lead to breakdowns in communication across key teams. If communications are not explicitly managed in a way that is transparent and accessible, failure is likely in the future.

### Making Quality Software Is Hard

WIP

[1]: https://en.wikipedia.org/wiki/DevOps
[2]: https://en.wikipedia.org/wiki/DevOps#Goals
[3]: https://en.wikipedia.org/wiki/Eating_your_own_dog_food
[4]: https://12factor.net/
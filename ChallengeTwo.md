# Challenge Two: Pivot!

This time, the goal is to learn about how to properly design a robust pivoting mechanism. This also includes learning
how to design with belts, chains, and gears. Pivots are used in everything from intakes to shooters to pivoting
arms/elevators, and learning how to design one is important.

The different levels on this one each kind of correspond to a different project rather than building off each other in
the same document like the last one. They should still be worked through in order however, as the concepts from each are
carried over.

Also if you haven't completed at least the second level of the [first challenge](ChallengeOne), make sure to do that
before starting this one!


Please create your document in [this folder](https://cad.onshape.com/documents?nodeId=e88ddfb7c2e5fb07f133a912&resourceType=folder) so everyone can look at and learn from each other's designs!

<details>
<summary>Level One</summary>

### Level One: Gearboxes

This level you will be learning how to use belts and gears by designing a simple gearbox. You will also learn how to find
the correct center-to-center distance between them using onshape featurescripts.
https://www.frcdesign.org/learning-course/stage1/1B-powerTransmissions/

![](media/challengetwo/LevelOneComplete.png)

</details>


<details>
<summary>Level Two</summary>

### Level Two: Pivot!

Now it's time to cad an actual pivot! Note that this is a larger leap in difficultly than the previous steps, as there
isn't a step-by-step for everything. If you are ever stuck or need help with something, ask in the discord thread that I
will definitely remember to make.

As a bonus challenge after you're done this one, try to replace the max planetary gearboxes with a custom
belt/gear/chain system like what you designed in level one!

https://www.frcdesign.org/learning-course/stage2/2C-deadaxlePivot/

![](media/challengetwo/LevelTwoComplete.png)

</details>



<details>
<summary>Level Three</summary>

### Level Three: More Pivot!

Now that you have one pivot, why not make some more? Find a robot with a pivot and try to make one based off it! If you
don't want to make another pivot (understandable), I'd still recommend checking out some of the examples just to see
some different ways teams approach this. You can use any of the examples at the end, or find your own! It can be from
any season/game. It can be for an arm, shooter, intake, whatever.

Here are some important things to look at which different robots may do differently:

- Shaft type
    - Round tube (various diameters)
    - Various splines ([MAXSpline](https://www.revrobotics.com/rev-21-2520/)
      and [SplineXL](https://wcproducts.com/products/splinexl) being some of the main ones)
- Chain tensioning
- Full-width shaft, or two split sections
- Position tracking (how an encoder may be mounted)

This is an example of one I made based on the 2910 2023 robot: https://cad.onshape.com/documents/bdc1804d074dba82a23358e3/w/d0e70ac973204c8bb1775330/e/48d80eda8c295d57163cd853

![](media/challengetwo/LevelThreeExample.png)

</details>

## Examples

Here are some examples of cool robots with pivots from the last few years:

<details>
<summary>2910 2023</summary>

Basically the go-to example for a cool pivot robot

- Cool chain tensioner
- Large diameter axle

[Onshape Link](https://cad.onshape.com/documents/43505c3f750efb19e995ad36/w/e246489aced2d23991a0f2a1/e/0237a300633b2cf31e173173)

![](media/challengetwo/2910Pivot.png)

</details>

<details>
<summary>4303 (2485/364 Cadathon Robot)</summary>

Not a real robot from not a real team, but has lots of good pivot examples in the arm and intake

- Intake pivot is liveaxle spline
- All motors for the second pivot stage are still mounted in the drivetrain

[Onshape Link](https://cad.onshape.com/documents/96861152c57c8ed9e911e5e0/w/6b4942b06c8d0296a7185ef8/e/c29fb9728ea7a83895f3081d)

![](media/challengetwo/4303Pivot.png)

</details>

<details>

<summary>125 2023</summary>

The main thing here is the wrist pivot, the other one is not as cool

- Very simple
- 3d printed herringbone gears instead of chain/belts
- CANCoder for tracking rotation

[Onshape Link](https://cad.onshape.com/documents/baa29b1cd9da0985153de87e/w/0cf031d83fdbbf2834c29522/e/73ac14a34514841442bcec2d)

![](media/challengetwo/125Wrist.png)

</details>

<details>
<summary>1690 2024</summary>

- Sort of like 125's wrist
- Motors are on the moving part
- Uses a sector gear instead of a large chain and sprocket

[Onshape Link](https://cad.onshape.com/documents/065fb1a7f111b2de05ba208b/w/67f48a3bae8c68dc38e22239/e/e16d7c04df2851292695e2e5)

![](media/challengetwo/1690Pivot.png)

</details>

<details>
<summary>6328 2023</summary>

- Two pivots in one!
- Off-axis encoder connected with 3d printed gears

[Onshape Link](https://cad.onshape.com/documents/7b17c8664d1313c397a0fcf3/w/61b5c8329f7f5c6023f50c77/e/58bc5035e6e718d34ade872d)

![](media/challengetwo/6328Pivot.png)
</details>

<details>
<summary>6036 2024</summary>

- Uses a different style of chain tensioner vs the rest of the examples
- Off-axis encoder

[Onshape Link](https://cad.onshape.com/documents/b8e6794afb3a0d96fa312ae1/v/a47e847b9518dc43066543ac/e/1d767442ba2af50a6d55f05b)

![](media/challengetwo/6036Pivot.png)

</details>

---

![](media/challengetwo/pivot!.gif)
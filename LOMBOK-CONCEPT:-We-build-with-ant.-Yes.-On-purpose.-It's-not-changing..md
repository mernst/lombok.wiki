## Lombok's build

Lombok's build is extremely complicated. We build the same source files multiple times, targeted at different JVM releases, using a mix of ecj and javac. We even compile stubs that are only used for further compiles and explicitly should not be included in the final product. We do our own take on striping (sometimes called shading), and we outright run custom code during builds for amongst other things building the lombok website.

Thus, please understand: Lombok's build process is itself a piece of software and thus the benefit of 'standardizing' to 'things people are familiar with' is just out the door. It's not happening – you are not going to understand lombok's build without opening the build files and reading the code in there.

If we switch to maven, the entire build would simply be to call a custom written maven plugin that is as complicated (or worse) as our current ant build. Other than a giant waste of time, this gets you absolutely nothing.

if we switch to gradle it won't be quite as bad, as gradle is a lot nicer for custom 'coding' in your build, but it's not going to be significantly simpler to understand than our current ant based build.

## I know! I'll rewrite the build infra to maven / gradle / sbt / kobalt / etc...

Please don't. I'm pretty sure this is what's going on: You look at lombok's `build.xml` and you think: Wow! I don't understand any of this! It's sooo complicated!

Which is true: it is complicated. Because it just is. Intrinsically so.

Then you think: Oh, it must be ant. I bet if I replace this with maven or gradle it'll be so much simpler so why don't I make myself useful and contribute a pom.xml or build.gradle?

But therein lies the error: Lombok's build is going to be complicated no matter what build system you use.

## But ant is just bad

Absolutisms don't work well in programming. Consider the context: There are _vanishingly_ few projects that have complicated builds. And lombok goes a step further: I wouldn't be surprised if lombok is the most complex build amongst all java projects on all of github.

Given all that, the build tool you use is a fancy launcher for custom code, at which point any particular benefits or inferiorities you'd like to extoll kind of go out the door.

## I really do think the build could be better though

You're probably not wrong there!

A few points of improvement we can think of:

* Currently, some of our build is built with ecj (and the ecj version we use for this is 'locked in' because it is pulled in as a build dependency via ivy: It's a download we control), which is a recent improvement because javac, starting with JDK9, can no longer produce the required JVM1.5 targeted builds. It'd be better and more consistent (specifically, you'd be less dependent on having, for example, JDK9+ as runtime java when running the build, which is currently a requirement) if ecj was used for _every_ compile.
* The build should be even more specific about bootclasspaths than it already is, to reduce the dependency on the installed JDK as much as possible.
* The test targets in the ant build should be more easily configurable to run against whatever installed eclipse you'd like to point it at, in order to make it simpler to test lombok against specific eclipses.

Before putting in the effort to rewrite the build to another build system, please talk to us first, and please address why you think this improves things. "Maven is better" or "gradle is better" or similar arguments will not be sufficient to convince us.

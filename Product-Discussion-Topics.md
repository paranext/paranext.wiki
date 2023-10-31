# Plans for Duplicative Extensions (categories)
In a system where various entities are empowered to build their own extensions, it is very possible that there could exist more than one extension to perform a single task.  A common example is Biblical Terms Tracking.  Assuming there are two Biblical Terms tools loaded in a given user's platform, what should happen when the user clicks on the "launch Biblical Terms" button?

There are several possibilities:
1. Both extensions could appear.
1. One extension could appear because the user configured his *platform* to favor one over the other.
1. One extension could appear because the *project* is configured to favor one over the other.

This problem does not actually exist yet - it is only conjectured that this could in fact happen if duplicative extensions are created.  Until such a situation exists, engineering a solution is a violation of the [YAGNI principle](https://en.wikipedia.org/wiki/You_aren't_gonna_need_it). At this time I would like to be aware of this potential future need, but not to actually design or build a detailed solution. 

# Packaging (white label application concept)
Since Platform.Bible is a configurable desktop system, it could be shipped in various configurations with one collection of extensions or another pre-loaded into the published distribution.  One obvious example would be an installable package that includes all of the Paratext.Bible extensions along with the Platform.  The interesting question is what does the desktop application look like in these cases?  Is the app then branded as Paratext?  could there be a Biblica branded version? or an SIL branded version?  What happens if I have the Biblical branded version and then I add all of the Paratext extensions?  Does it then get the Paratext branding?  Many strange possibilities exist.

The decision of the Platform.Bible team is that the desktop application will always be branded as Platform.Bible.  The intention of this development effort is to build an organization-neutral platform that serves the Bible translation community as a whole.  While we all love our various brands, we are intentionally setting those aside in order to work together more seamlessly, in harmony and unity.
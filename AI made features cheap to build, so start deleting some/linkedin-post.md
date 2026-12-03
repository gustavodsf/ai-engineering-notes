In the projects I work on today, we don't measure which features people actually use. It is a feeling, but I keep noticing it: the more code we ship, the less we stop to look at what we could remove.

Now that code is cheap to write, I think we should look at what still needs maintenance and what we can delete, even if only to keep the context smaller. Agents make it cheap to add a feature, but every feature we keep still has to be tested, upgraded and debugged, whether anyone uses it or not. GitClear's 2026 report looked at 623 million code changes and found that the share touching code older than a year fell by 74% since 2023, while duplicated blocks went up 81%. It doesn't prove we are keeping dead features, but it fits a pattern where adding speeds up and cleaning up falls behind.

My view is that a team should write down how it will know a feature worked, with a date to check, before building it. And deleting a feature should feel as normal as shipping one, even though I know that is easier to say than to do.

I wrote the longer version on dev.to, with the sources and the steps I would follow. Link in the first comment.

How does your team decide when something should go?

#SoftwareEngineering #AIEngineering

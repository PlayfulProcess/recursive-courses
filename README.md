# recursive-courses

Public-domain courses by [PlayfulProcess](https://recursive.eco). MDX files, no build step, served via raw GitHub and GitHub Pages.

## Work in progress

This is a work in progress. I published it mainly so the pages could be served, and it isn't
finished. Contributors are welcome: open an issue or send a pull request, however small.

The idea behind [recursive.eco](https://recursive.eco) is a hypothesis, not a claim: that we may
need to learn together how to create the conditions for recursive eco-improvement, rather than
race toward recursive self-improvement.

If your work appears here and you'd like it featured differently, removed, or given a shelf of
your own, please write to pp@playfulprocess.com.

## Structure

```
_collection.json                          ← index of all courses
courses/<slug>/course.mdx                 ← the course content
```

## How it's used (Dec 17 2026)

This repo now holds one course, *Build a tarot deck with Claude*. The other courses moved into
the repos of their subjects as grammars, read in recursive.eco's Play view: the tarot courses in
[recursive-tarot](https://github.com/PlayfulProcess/recursive-tarot) (`tarot/*-course/`) since
Oct 23 2026, and the AI and learning courses in
[recursive-learning](https://github.com/PlayfulProcess/recursive-learning).

- The recursive.eco assistant can still read a course here by its slug (its `get_course` tool).
- Any site can render the MDX from the raw URL: no API, no auth.

## License

CC-BY-SA-4.0 · curated by PlayfulProcess

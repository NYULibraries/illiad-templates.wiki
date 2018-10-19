## What is ILLiad?

[ILLiad](https://ill.library.nyu.edu) is Interlibrary Loan software developed by [Atlas Systems](https://www.atlas-sys.com/illiad/) but distributed and maintained by [OCLC](http://www.oclc.org/en/illiad.html). Read more about the [components of ILLiad](ILLiad).

## What are illiad-templates?

As you [have now read](ILLiad), ILLiad's web interface has view templates in a part-HTML, part-proprietary-markup format. The `illiad-templates` repos automates the build from Ruby objects to the HTML templates, which are scaffolded using Mustache.

## Roadmap

- Factor out custom static-page generator in favor or Jekyll, Hugo, etc.
- Upgrade layout/styles with Material, Bootstrap, or something less out of date than Bootstrap 2.

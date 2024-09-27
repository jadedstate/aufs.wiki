There is only 1 rule with AUFS, scale must be absent from the system for it to exist.

If scale is existent then AUFS isn't. Unless there are no limits AUFS can't/won't be present. If you do something which brings scale into your environment then AUFS won't be available to you.

We must have no scale because it's only then that we can be free to define the boundaries within which our data will exist. There's endless amounts of knowledge to be acquired (I think) but this much I know - [parquet](https://www.databricks.com/glossary/what-is-parquet) is how AUFS presents right now.

I've no real understanding of any of this, unless I do, but it's very clear that it's immutability which removes scale. And that it's by using parquet's components with this understanding alone which makes AUFS from a parquet file. What I've come to understand in the past few weeks of tinkering is that I'm not using parquet is envisioned but that it's possible I may be using it "perfectly" from a data standpoint and it would seem likely that this is another factor required for the disallowing of scale.
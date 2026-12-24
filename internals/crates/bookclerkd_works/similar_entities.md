# bookclerkd_works::similar_entities

What a series, author or narrator is known for, and the ones most like
it: `GET /api/series/{id}/similar` and
`GET /api/contributors/{id}/similar`.

A series or person points where its books point: the mean of the
books' vectors, with what every book of the library shares taken out
(`WorkMatrix::mean`). Two are alike when those means are. Books are
placed by the data model alone (`series_entries`, `credits`); no title
or name is compared.

Every series and person is not measured each time. The books nearest
to the mean are looked up in this node's index, and the store's books
by what a store relates to these books or files under the same genre
(`store_works`); who those books belong to is measured, by all of
their books and not only the near ones.

The caller's scope is applied before anything is measured
(`scoped_works`), so a hidden book moves no order. Lists ask no
model while they are read: a store book never embedded is embedded in
the background and counts at the next read (`pending`). See
`docs/internals/discovery.md`, *Similar series and people*.

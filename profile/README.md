<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/go-gorf/gorf/main/docs/img/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/go-gorf/gorf/main/docs/img/logo-light.svg" alt="GORF" width="200">
  </picture>
</p>

<p align="center">A Django inspired REST framework for Go, built on <a href="https://github.com/gin-gonic/gin">Gin</a>.</p>

<p align="center">
  <a href="https://go-gorf.github.io/gorf/">Guide</a> ·
  <a href="https://go-gorf.github.io/gorf/tutorial/">Tutorial</a> ·
  <a href="https://pkg.go.dev/github.com/go-gorf/gorf">API reference</a> ·
  <a href="https://github.com/go-gorf/gorf">Source</a>
</p>

Describe a model once, and gorf serves it as a REST resource: list, create,
retrieve, update and delete, with validation, permissions, pagination,
filtering, search, ordering and an OpenAPI document.

```go
type Todo struct {
	gormi.Model
	Title string `json:"title" binding:"required,max=200"`
	Done  bool   `json:"done"`
}

todos := &gorf.ViewSet[Todo]{
	Repo:         gormi.MustRepository[Todo](db),
	Permissions:  []gorf.Permission{gorf.IsAuthenticatedOrReadOnly},
	FilterFields: []string{"done"},
	SearchFields: []string{"title"},
}
todos.Register(r.Group("/api"), "/todos")
```

- **Projects and apps**, as in Django: an app written for one project can be registered in another.
- **Sign-in your way**: users in your own database, any OpenID Connect provider, Amazon Cognito, or an authenticator of your own.
- **An admin for every project**, compiled into your program: nothing else to deploy.
- **One command to start**: `gorf startproject shop`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/go-gorf/gorf/main/docs/img/admin-list-dark.png">
  <img src="https://raw.githubusercontent.com/go-gorf/gorf/main/docs/img/admin-list-light.png" alt="The admin's list of todos">
</picture>

```bash
go install github.com/go-gorf/gorf/cmd/gorf@latest
gorf startproject shop
cd shop && gorf runserver
```

Everything lives in one repository, [go-gorf/gorf](https://github.com/go-gorf/gorf):
the framework, sign-in, the admin and the `gorf` command.

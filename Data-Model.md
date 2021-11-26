# User

## Description

A logged in user of the Zula application.

## Typescript Representation

```typescript
export interface User {
    id: string;
    email: string;
    displayName: string;
}

export interface UsersList {
    items: User[];
}
```
## Golang Representation

```go
type User struct {
	ID          string `json:"id" bson:"id"`
	Email       string `json:"email" bson:"email"`
	DisplayName string `json:"displayName" bson:"displayName"`
}

type UsersList struct {
	Items []*User `json:"items"`
}

func (uL *UsersList) GetUserById(id string) (*User, error) ...
```

# Account

### Description

An account belonging to a user, which may contain sub accounts (akin to sub-accounts in Netflix).

### Typescript Representation

```typescript
export interface SubAccount {
    id: string;
    displayName: string;
}

export interface Account {
    id: string;
    userId: string;
    subAccounts: SubAccount[];
}

export interface AccountsList {
    items: Account[];
}
```

### Golang Representation

```go
type SubAccount struct {
	ID          string `json:"id" bson:"id"`
	DisplayName string `json:"displayName" bson:"displayName"`
}

type Account struct {
	ID          string        `json:"id" bson:"id"`
	UserID      string        `json:"userId" bson:"userId"`
	SubAccounts []*SubAccount `json:"subAccounts" bson:"subAccounts"`
}

type AccountsList struct {
	Items []*Account `json:"items"`
}

func (aL *AccountsList) GetAccountById(id string) (*Account, error) ...
```

# Book

A book and its different translations.

## Description

## Typescript Representation

```typescript
export interface BookImageLink {
    id: string;
    uri: string;
    order: number;
}

export interface BookTranslation {
    id: string;
    locale: string;
    title: string;
    content: BookImageLink[];
}

export interface Book {
    id: string;
    translations: BookTranslation[];
}

export interface BooksList {
    items: Book[];
}
```

## Golang Representation

```go
type BookImageLink struct {
	ID    string `json:"id" bson:"id"`
	URI   string `json:"uri" bson:"uri"`
	Order int    `json:"order" bson:"order"`
}

type BookTranslation struct {
	ID      string           `json:"id" bson:"id"`
	Locale  string           `json:"locale" bson:"locale"`
	Title   string           `json:"title" bson:"title"`
	Content []*BookImageLink `json:"content" bson:"content"`
}

type Book struct {
	ID           string             `json:"id" bson:"id"`
	Translations []*BookTranslation `json:"translations" bson:"translations"`
}

type BooksList struct {
	Items []*Book `json:"items"`
}

func (bL *BooksList) GetBookById(id string) (*Book, error) ...

func (bL *BooksList) GetBooksWithLocale(locale string) *BooksList ...
```
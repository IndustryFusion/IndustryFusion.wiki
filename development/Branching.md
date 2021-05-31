# Branching Concept

Our branching concept is inspired by [Git Flow](https://www.atlassian.com/de/git/tutorials/comparing-workflows/gitflow-workflow)


# Branches

## main
- Productive code branch.
- Is deployed to the production environment.

## development
- For now the release branch for the next upcomming release.
- Is deployed to the development environment.

## Feature and Hotfix Branches

### Naming
- Based on the ticket ID with a hyphen.
- Example: `IF-33_create_something`

## Lifecycles

### Feature Branches
- Starts from `development`.
- Must be merged to `development`. 

### Hotfix Branches
- Starts from `main`
- Must be merged to `main` and `development`. 

# Commits
- Commit message should always start with the ticket ID followed by a colon.  
- Example `IF-33: create something`

# Managing Versions on Configuration files

## General Instructions

1. Only the boilerplate of the configuration file should be committed
2. Never commit with values for the configuration.

## Committing Configuration file

- Use only boilerplate of the configuration file.
 
```html
export const dbConfig = {
    host: '',
    user: '',
    password: '',
    database: ''
}
```

## Ignoring Versioning

Some files in a repository change often but are rarely committed. Usually, these are various local configuration files that are edited, but should never be committed upstream. Git lets developers ignore those files by assuming they are unchanged.
1. In Terminal, navigate to the location of your Git repository.
2. Run the following command in your terminal:

```git update-index --assume-unchanged path/to/config-file.ts```

Once files are marked like this, Git completely ignores any changes on it. It will never show up when running `git status` or `git diff`, nor will it ever be committed.

- To make Git track the file again, simply run:

```git update-index --no-assume-unchanged path/to/config-file.ts.```
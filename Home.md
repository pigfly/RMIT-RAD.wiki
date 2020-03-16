# Welcome to the RMIT-RAD wiki!

## How to ask for help

### New Issue Checklist
* [x]  Check if your repo is the latest version 
* [x]  I read the [How to ask questions](http://www.catb.org/esr/faqs/smart-questions.html)
* [x]  I have googled the error on the internet
* [x]  I searched for [existing GitHub issues](https://github.com/pigfly/RMIT-RAD/issues)

### Issue Description
When I configure my gym action with `export_method: "developer-id"`, the action fails when gym is attempting to work with the exported archive. I have replicated this problem with a sample project, attached.

This appears to be a regression in the `2.141` release. If pin to version `2.140`, this command succeeds. If I pin to version `2.141` or later, this command fails.

##### Command executed
`bundle exec rails build_release`

#### Environment

| Key                 | Value                                |
|---------------------|--------------------------------------|
| OS                  | Windows Home/Linux...                |
| Ruby                | 2.6.3                                |
| Bundler?            | false                                |
| Git                 | git version 2.21.1 (Apple Git-122.3) |
| Rails               | 5.1.3                                |
| Installation Source | /usr/local/bin/docker                |

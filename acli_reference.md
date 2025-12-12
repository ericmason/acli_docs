# Atlassian CLI (`acli`) Reference

Primary index: [Atlassian CLI command reference](https://developer.atlassian.com/cloud/acli/reference/commands/)

## `acli`

- **What it is**: Atlassian Command Line Interface root command.
- **Common option**:

```bash
acli --help
```

## `acli admin`

- **What it is**: Atlassian Administration (org/admin) command group.
- **Subcommands (index)**:
  - `acli admin auth`
  - `acli admin user`

## `acli admin auth`

- **What it is**: Authentication for Atlassian admin/org tasks.
- **Subcommands (index)**:
  - `acli admin auth login` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/admin-auth-login/))

### `acli admin auth login`

- **Synopsis**:

```bash
acli admin auth login [flags]
```

- **Options**:
  - `-e, --email string`: admin email
  - `--token`: read API key from stdin
  - `-h, --help`: help
- **Examples**:

```bash
acli admin auth login --email admin@atlassian.com --token < token.txt

echo "<token>" | acli admin auth login --email admin@atlassian.com --token
```

## `acli admin user`

- **What it is**: Managed account lifecycle operations (activate/deactivate/delete/cancel delete).
- **Key subcommands (index)**:
  - `acli admin user activate` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/admin-user-activate/))
  - `acli admin user deactivate` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/admin-user-deactivate/))
  - `acli admin user delete` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/admin-user-delete/))
  - `acli admin user cancel-delete` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/admin-user-cancel-delete/))

### `acli admin user activate`

- **Options**:
  - `-e, --email string`: comma-separated emails
  - `--id string`: comma-separated Atlassian account IDs
  - `-f, --from-file string`: read emails/IDs from file
  - `--ignore-errors`: continue on errors
  - `--json`: JSON output
  - `-h, --help`: help
- **Examples**:

```bash
acli admin user activate --email john@example.com,anna@example.com
acli admin user activate --id abcd,123
acli admin user activate --from-file listofmails.txt
```

### `acli admin user deactivate`

- **Options**:
  - `-e, --email string`: comma-separated emails
  - `--id string`: comma-separated Atlassian account IDs
  - `-f, --from-file string`: read emails/IDs from file
  - `--ignore-errors`: continue on errors
  - `--json`: JSON output
  - `-h, --help`: help
- **Examples**:

```bash
acli admin user deactivate --email john@example.com,anna@example.com
acli admin user deactivate --id abcd123
acli admin user deactivate --from-file listofmails.txt
```

### `acli admin user delete`

- **Options**:
  - `--email string`: comma-separated emails
  - `--id string`: comma-separated Atlassian account IDs
  - `--from-file string`: read emails/IDs from file
  - `--ignore-errors`: continue on errors
  - `--json`: JSON output
  - `-h, --help`: help
- **Examples**:

```bash
acli admin user delete --email abc@atlassian.com,def@atlassian.com
acli admin user delete --id 721217379117310973,721217379117310974
acli admin user delete --from-file listofmails.txt
```

### `acli admin user cancel-delete`

- **Options**:
  - `--email string`: comma-separated emails
  - `--id string`: comma-separated Atlassian account IDs
  - `--from-file string`: read emails/IDs from file
  - `--ignore-errors`: continue on errors
  - `--json`: JSON output
  - `-h, --help`: help
- **Examples**:

```bash
acli admin user cancel-delete --email abc@atlassian.com
acli admin user cancel-delete --id 721217379117310973
acli admin user cancel-delete --from-file listofmails.txt
```

## `acli feedback`

- **What it is**: Submit a request / report a problem to Atlassian.
- **Docs**: [feedback](https://developer.atlassian.com/cloud/acli/reference/commands/feedback/)

- **Synopsis**:

```bash
acli feedback [flags]
```

- **Options**:
  - `-a, --attachments strings`
  - `-d, --details string`
  - `-e, --email string`
  - `-s, --summary string`
  - `-t, --time string` (e.g. `1h`, `15m`)
  - `-h, --help`
- **Example**:

```bash
acli feedback --summary "I have a problem" --details "I have a problem with the acli" --email "user@atlassian.com"
```

## `acli jira`

- **What it is**: Jira Cloud command group.
- **Subcommands (index)**:
  - `acli jira auth`
  - `acli jira board`
  - `acli jira dashboard`
  - `acli jira field`
  - `acli jira filter`
  - `acli jira project`
  - `acli jira sprint`
  - `acli jira workitem`

## `acli jira auth`

- **What it is**: Jira authentication and account switching.
- **Docs**:
  - `acli jira auth login` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/jira-auth-login/))
  - `acli jira auth switch` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/jira-auth-switch/))

### `acli jira auth login`

- **Options**:
  - `-e, --email string`: Atlassian account email
  - `-s, --site string`: Atlassian site (e.g. `example.atlassian.net`)
  - `--token`: read API token from stdin
  - `-w, --web`: authenticate via browser (OAuth)
  - `-h, --help`: help
- **Examples**:

```bash
acli jira auth login --web

acli jira auth login --site "mysite.atlassian.net" --email "user@atlassian.com" --token < token.txt

echo "<token>" | acli jira auth login --site "mysite.atlassian.net" --email "user@atlassian.com" --token
```

### `acli jira auth switch`

- **Options**:
  - `-e, --email string`: Atlassian account email
  - `-s, --site string`: Atlassian site
  - `-h, --help`: help
- **Examples**:

```bash
acli jira auth switch
acli jira auth switch --site mysite.atlassian.net
acli jira auth switch --email user@atlassian.com
acli jira auth switch --site mysite.atlassian.net --email user@atlassian.com
```

## `acli jira board`

- **What it is**: Jira board search and board sprint listing.
- **Docs**:
  - `acli jira board search` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/jira-board-search/))
  - `acli jira board list-sprints` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/jira-board-list-sprints/))

### `acli jira board search`

- **Options**:
  - `--csv`: CSV output
  - `--filter string`: filter ID (not supported for next-gen boards)
  - `-h, --help`: help
  - `--json`: JSON output
  - `--limit int`: maximum boards to fetch (default 50)
  - `--name string`: board name partial match
  - `--orderBy string`: ordering (`name`, `-name`, `+name`)
  - `--paginate`: fetch all pages
  - `--private`: append private boards to end (default false; omits `name`/`type`)
  - `--project string`: project key relevance filter
  - `--type string`: `scrum`, `kanban`, `simple`
- **Examples**:

```bash
acli jira board search
acli jira board search --project "TEAM" --type scrum --limit 50 --json
```

### `acli jira board list-sprints`

- **Options**:
  - `--csv`: CSV output
  - `-h, --help`: help
  - `--id string`: board ID (required)
  - `--json`: JSON output
  - `--limit int`: maximum sprints to fetch (default 50)
  - `--paginate`: fetch all pages
  - `--state string`: `future`, `active`, `closed` (comma-separated)
- **Examples**:

```bash
acli jira board list-sprints --id 123
acli jira board list-sprints --id 123 --state active,closed
acli jira board list-sprints --id 123 --json
acli jira board list-sprints --id 123 --csv
```

## `acli jira dashboard`

- **What it is**: Jira dashboard search.
- **Docs**:
  - `acli jira dashboard search` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/jira-dashboard-search/))

### `acli jira dashboard search`

- **Synopsis**:

```bash
acli jira dashboard search [flags]
```

- **Options**:
  - `--csv`: CSV output
  - `-h, --help`: help
  - `--json`: JSON output
  - `-l, --limit int`: maximum dashboards to fetch (default 30)
  - `-n, --name string`: dashboard name partial match (case-insensitive)
  - `-e, --owner string`: owner email
  - `--paginate`: fetch all pages
- **Examples**:

```bash
acli jira dashboard search
acli jira dashboard search --paginate --csv
acli jira dashboard search --limit 5 --json
acli jira dashboard search --owner user@atlassian.com --name 'report'
```

## `acli jira field`

- **What it is**: Jira custom field operations.
- **Docs**: [jira field](https://developer.atlassian.com/cloud/acli/reference/commands/jira-field/)

### `acli jira field create`

- **Docs**: [jira field create](https://developer.atlassian.com/cloud/acli/reference/commands/jira-field-create/)
- **Options**:
  - `--name string`
  - `--type string`
  - `--description string`
  - `--searcherKey string`
  - `--json`
  - `-h, --help`
- **Examples**:

```bash
acli jira field create --name "Customer Name" --type "com.atlassian.jira.plugin.system.customfieldtypes:textfield"
acli jira field create --name "Release Date" --type "com.atlassian.jira.plugin.system.customfieldtypes:datepicker" --description "The planned release date for this feature"
```

## `acli jira filter`

- **What it is**: Jira filter operations.
- **Docs**: [jira filter](https://developer.atlassian.com/cloud/acli/reference/commands/jira-filter/)

### `acli jira filter search`

- **Docs**: [jira filter search](https://developer.atlassian.com/cloud/acli/reference/commands/jira-filter-search/)
- **Options**:
  - `--csv`: CSV output
  - `-h, --help`: help
  - `--json`: JSON output
  - `-l, --limit int`: maximum filters to fetch (default 30)
  - `-n, --name string`: filter name partial match (case-insensitive)
  - `-e, --owner string`: owner email
  - `--paginate`: fetch all pages
- **Examples**:

```bash
acli jira filter search
acli jira filter search --paginate --csv
acli jira filter search --limit 5 --json
acli jira filter search --owner user@atlassian.com --name 'report'
```

### `acli jira filter change-owner`

- **Docs**: [jira filter change-owner](https://developer.atlassian.com/cloud/acli/reference/commands/jira-filter-change-owner/)
- **Options**:
  - `-f, --from-file string`: file of filter IDs
  - `-h, --help`: help
  - `--id string`: filter IDs
  - `--ignore-errors`: continue on errors
  - `--json`: JSON output
  - `--owner string`: new owner email
- **Example**:

```bash
acli jira filter change-owner --id 123,1234,12345 --owner anna@pandora.com
```

## `acli jira project`

- **What it is**: Jira project operations.
- **Docs**: [jira project](https://developer.atlassian.com/cloud/acli/reference/commands/jira-project/)

### `acli jira project create`

- **Docs**: [jira project create](https://developer.atlassian.com/cloud/acli/reference/commands/jira-project-create/)
- **Options**:
  - `-f, --from-project string`: clone an existing company-managed project
  - `-k, --key string`: new project key
  - `-n, --name string`: new project name
  - `-d, --description string`: project description
  - `-u, --url string`: project URL
  - `-l, --lead-email string`: lead email (defaults to parent project lead)
  - `-j, --from-json string`: read project details from JSON file
  - `-g, --generate-json`: generate JSON template for project creation
  - `-h, --help`: help
- **Example**:

```bash
acli jira project create --from-project "TEAM" --key "NEWTEAM" --name "New Project"
```

### `acli jira project list`

- **Docs**: [jira project list](https://developer.atlassian.com/cloud/acli/reference/commands/jira-project-list/)
- **Options**:
  - `-h, --help`
  - `--json`
  - `-l, --limit int` (default 30)
  - `--paginate` (ignores `--limit`)
  - `--recent` (up to 20)
- **Example**:

```bash
acli jira project list --paginate --json
```

### `acli jira project update`

- **Docs**: [jira project update](https://developer.atlassian.com/cloud/acli/reference/commands/jira-project-update/)
- **Options**:
  - `-p, --project-key string`: project key to update
  - `-k, --key string`: new project key
  - `-n, --name string`: new project name
  - `-d, --description string`: new project description
  - `-u, --url string`: new project URL
  - `-l, --lead-email string`: new project lead email
  - `-j, --from-json string`: read updated project details from JSON file
  - `-g, --generate-json`: generate JSON template for project update
  - `-h, --help`: help
- **Example**:

```bash
acli jira project update --project-key "PROJECT_KEY" --name "Updated Project Name" --description "Updated description"
```

## `acli jira sprint`

- **What it is**: Jira sprint operations.
- **Docs**:
  - `acli jira sprint list-workitems` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/jira-sprint-list-workitems/))

### `acli jira sprint list-workitems`

- **Options**:
  - `--board int` (required)
  - `--sprint int` (required)
  - `--csv`
  - `--fields string` (default: `key,issuetype,summary,assignee,priority,status`)
  - `-h, --help`
  - `--jql string`
  - `--json`
  - `--limit int` (default 50)
  - `--paginate`
- **Example**:

```bash
acli jira sprint list-workitems --sprint 1 --board 6
```

## `acli jira workitem`

- **What it is**: Jira work item (issue) operations (create/search/view/assign/transition/comment, etc.).
- **Docs (common)**:
  - `acli jira workitem create` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-create/))
  - `acli jira workitem search` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-search/))
  - `acli jira workitem view` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-view/))
  - `acli jira workitem assign` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-assign/))
  - `acli jira workitem transition` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-transition/))
  - `acli jira workitem comment create` ([docs](https://developer.atlassian.com/cloud/acli/reference/commands/jira-workitem-comment-create))

### `acli jira workitem create`

- **Options**:
  - `-p, --project string`
  - `-t, --type string`
  - `-s, --summary string`
  - `-d, --description string` / `--description-file string`
  - `-a, --assignee string`
  - `-l, --label strings`
  - `--from-json string`, `--generate-json`
  - `-e, --editor`
  - `-f, --from-file string`
  - `--parent string`
  - `--json`
  - `-h, --help`
- **Example**:

```bash
acli jira workitem create --summary "New Task" --project "TEAM" --type "Task"
```

### `acli jira workitem search`

- **Options**:
  - `--count`
  - `--csv`
  - `-f, --fields string` (default: `issuetype,key,assignee,priority,status,summary`)
  - `--filter string`
  - `-h, --help`
  - `-j, --jql string`
  - `--json`
  - `-l, --limit int`
  - `--paginate`
  - `-w, --web`
- **Example**:

```bash
acli jira workitem search --jql 'project = TEAM AND status = "To Do"' --fields "key,summary,assignee,status" --csv
```

### `acli jira workitem view`

- **Options**:
  - `-f, --fields string`
  - `-h, --help`
  - `--json`
  - `-w, --web`
- **Examples**:

```bash
acli jira workitem view KEY-123
acli jira workitem view KEY-123 --fields summary,comment
acli jira workitem view KEY-123 --web
```

### `acli jira workitem assign`

- **Options**:
  - `-a, --assignee string`
  - `--filter string`
  - `-f, --from-file string`
  - `-h, --help`
  - `--ignore-errors`
  - `--jql string`
  - `--json`
  - `-k, --key string`
  - `--remove-assignee`
  - `-y, --yes`
- **Examples**:

```bash
acli jira workitem assign --key "KEY-1" --assignee "@me"
acli jira workitem assign --jql "project = TEAM" --assignee "user@atlassian.com"
```

### `acli jira workitem transition`

- **Options**:
  - `-s, --status string`
  - `-k, --key string` / `--jql string` / `--filter string`
  - `--ignore-errors`
  - `--json`
  - `-y, --yes`
  - `-h, --help`
- **Examples**:

```bash
acli jira workitem transition --key "KEY-1,KEY-2" --status "Done"
acli jira workitem transition --jql "project = TEAM" --status "In Progress"
acli jira workitem transition --filter 10001 --status "To Do" --yes
```

### `acli jira workitem comment create`

- **Options**:
  - `-b, --body string`
  - `-F, --body-file string`
  - `-e, --edit-last`
  - `--editor`
  - `--filter string`
  - `-h, --help`
  - `--ignore-errors`
  - `--jql string`
  - `--json`
  - `-k, --key string`
- **Examples**:

```bash
acli jira workitem comment create --key "KEY-1" --body "This is a comment"
acli jira workitem comment create --key "KEY-1" --body-file "comment.txt"
```

## `acli rovodev`

- **What it is**: Rovo Dev command group.
- **Subcommands (index)**:
  - `acli rovodev auth`

## `acli rovodev auth`

- **What it is**: Authentication for Rovo Dev.
- **Docs**: [rovodev auth](https://developer.atlassian.com/cloud/acli/reference/commands/rovodev-auth/)

### `acli rovodev auth login`

- **Docs**: [rovodev auth login](https://developer.atlassian.com/cloud/acli/reference/commands/rovodev-auth-login/)
- **Options**:
  - `-e, --email string`
  - `--token`
  - `-h, --help`
- **Examples**:

```bash
acli rovodev auth login
acli rovodev auth login --email "user@atlassian.com" --token < token.txt
```

### `acli rovodev auth status`

- **Docs**: [rovodev auth status](https://developer.atlassian.com/cloud/acli/reference/commands/rovodev-auth-status)
- **Options**:
  - `-h, --help`
- **Example**:

```bash
acli rovodev auth status
```

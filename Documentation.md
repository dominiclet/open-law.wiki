# Front-end

# Back-end
## Storing case summary info
    {
        name: [case-name],
        citation: [**Array** of citations],
        link: [Link to PDF at Singapore law watch],
        tag: [**Array** of tags],
        lastEdit: [time of last edit],
        lastEditBy: [username of person of last edit],
        facts: [ *This is an array of Objects*
            {
                title: [title of sub-fact],
                content: [content of sub-fact]
            },
            ...
        ],
        holding: [ *This is an array of Objects*
            {
                title: [title of sub-holding],
                content: [content of sub-holding],
                tag: [**Array** of tags],
                ratio: [int where 0=obiter, 1=ratio, 2=not sure]
            },
            ...
        ],
        issues: [ *An array of strings*]
    }

To do:
* Paragraph numbers and nesting within content

## Storing category info
    {
        "category": [category],
        "cases": [**Array** of cases],
    }

### Each case in array of cases
    {
        "name": [name],
        "id": [id],
        "citation": [**Array** of citations]
        "lastEdit": [last edited time of case]
    }

## Storing user data
    {
        "name": [name],
        "class": [class of year],
        "username": [username],
        "password": [password],
        "email": [email],
        "recent_edits": [array of info of recently edited cases],
        "permissions": {
            "edit": [bool],
            "admin": [bool],
            "mod": [bool]
        },
        "stats": {
            "contributions": [number of contributions],
            "casesCreated": [number of cases created],
            "topReplied": [array of cases that user replied the most],
            "forumCount": [number of forum posts]
        },
        "badges": [array of badges],
        "lastLogin": [Date of last login]
    }

### Each contributions is stored like this

    {
        [category]: [number of contributions]
    }

### Each recent_edit is stored like this

    {
        "caseId": [case ID],
        "caseName": [case name],
        "caseCitation": [case citation]
    }
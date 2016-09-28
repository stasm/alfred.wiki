# `InboxContainer`

    {
        author: string,
        updates: Array<Update>,
        prevReportDate: Date,
        nextReportDate: Date,
        prevReportSlug: string
    }

# `ReportContainer`

    {
        updates: Array<Update>,
        reportDate: Date,
        reportSlug: string
    }

# `Update`

    {
        _id: string,
        author: string,
        channel: string,
        text: string,
        status: string,
        resolved: boolean,
        createdAt: Date,
        firstCreatedAt: Date,
        reportDate: Date,
        prev: string
    }

`status` can be one of the following: `inbox`, `event`, `todo`, `done`, `goal`, `struggle`, `achievement`, `archived`, `removed`.
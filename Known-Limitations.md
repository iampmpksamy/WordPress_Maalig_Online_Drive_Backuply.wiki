# Known limitations

Version 1.0.0 is experimental:

- Google Drive upload is not implemented as a complete, verified production flow.
- Restore references incomplete storage behavior and is not safe to rely on.
- Scheduled execution is not verified as a production-ready workflow.
- Archive creation can consume substantial disk, memory, and execution time.
- Retained local archives contain sensitive site files and database content.

Use an established backup product for production recovery requirements. Keep an independent backup outside the WordPress host and test restoration regularly.

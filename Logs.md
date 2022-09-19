This integration, and its supporting libraries, support some basic logging functionality. The defaults are to log only minimal necessary information to conserve space, and reduce processing time. However, then things do not go as planned debug logs are invaluable for fixing issues.

There are 4 basic log levels used:

- Error - critical failures or issues, these should always show up in logs, and may include stack traces when core errors occur. These are vital for finding and correcting errors, and any issue requests without them would rely on the ability to reproduce the error, which is not generally possible.

- Warning - Usually notifications of either an unexpected, but handled, result, or a configuration issue. Mostly this means a setting was ignored or a value was changed that the config was dependent on, but the code adjusted for this. These are not critical, but could cause things to be less performant if left unattended

- Info - Like Warning these are non-critical notices, usually meant to help trace issues but reporting what is working

- Debug - These are general, raw, low level notices necessary for debugging issues. These are extremely useful for reproducing a devices state with actually having the devices. Having this level of logging info provided with issues greatly reduces the time needed to fix an issue, however these are unfiltered values, and could very likely contain sensitive information so should be scrubbed before being posted with an issue.

to turn on debug logging, you need to edit the configuration.yaml of home assistant and either add or modify the
```yaml
logger:
    logs:
```
adding async_reolink.rest: debug to the end of the list so the support libs know to output debugging information.
```yaml
logger:
   logs:
      async_reolink.rest: debug
```

This will include async_reolink.rest entries in the logs which will include the request sent to all devices and the replies received.
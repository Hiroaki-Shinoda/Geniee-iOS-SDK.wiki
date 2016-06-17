## Debug logs Output

Analysis of SDK introduction trouble by outputting debug logs,  
you can specify cause.  
But, please do not output logs when you release application.

## Setting Debug logs output

- Set logs output flag  
    ```objc
    _adView.GNAdlogPriority = GNLogPriorityInfo;
    ```

- Set list of log output flag

    |  logs output flag   |  Output level  |
    |---------------- |------------|
    GNLogPriorityInfo | Output All logs
    GNLogPriorityWarn | Output "WRAN" and "ERROR"
    GNLogPriorityNone | Not Output logs

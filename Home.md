torbrowser-launcher has had frequent and debilitating bugs with it's update functionality and these bugs have been made much worse by the fact that it will not launch an un-updated version of the browser (even if the update is not critical such that the previous version still works).

To work around this issue you should use the following command to automatically launch the last installed version of the tor browser bundle which was installed by torbrowser-launcher BEFORE initiating the usual update/launch procedure:

`/home/user/.local/share/torbrowser/tbb/*/tor-browser_en-US/start-tor-browser -allow-remote && /usr/bin/torbrowser-launcher -allow-remote about:tor `
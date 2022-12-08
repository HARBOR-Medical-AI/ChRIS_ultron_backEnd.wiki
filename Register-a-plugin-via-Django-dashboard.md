Plugins are added to _ChRIS_ via the Django admin dashboard.

Publicly available plugins can be found in the _ChRIS Store_: https://chrisstore.co/

For these instructions, it assumes the _ChRIS_ backend API URL is http://localhost:8000/chris-admin/ and that a superuser `chris` with password `chris1234` is already created. This configuration is typical for a development environment.

There must be one or more compute resources registered to _ChRIS_. This can also be done from the Django admin dashboard.

1. Open http://localhost:8000/chris-admin/ in a web browser
2. Login wish superuser account: username `chris` password `chris1234`
3. Scroll down to "Plugins"
4. Click on the "Add" button next to "Plugins"

![image](https://user-images.githubusercontent.com/20404439/206479603-60794753-e7e0-41ef-8a8b-a0d199c3a377.png)

5. Choose compute resources (use <kbd>CTRL</kbd>-click for multiple selection)
6. Specify a plugin name to query the linked _ChRIS Store_ for plugins, or provide a _ChRIS Store_ plugin URL. An example of a _ChRIS Store_ plugin URL would be `https://chrisstore.co/api/v1/plugins/45/`

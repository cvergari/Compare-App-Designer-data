# Compare App Designer data

Compare App Designer data is a simple Matlab app to compare the time-efficiency of different writing and storing methods for large data in the context of the recent Matlab apps.

Historically, in graphic user interfaces (GUIs), small data was stored in the *handles* structure. Larger data was supposed to be stored and retrieved using the [setappdata()](https://fr.mathworks.com/help/matlab/ref/setappdata.html) and [getappdata()](https://fr.mathworks.com/help/matlab/ref/getappdata.html) functions, respectively.

In the most recent App Designer, data can be directly stored in as [properties](https://fr.mathworks.com/help/matlab/creating_guis/manage-properties-of-custom-ui-components-in-app-designer.html) in the app object.

But which method is the fastest ? You can can test it with this simple app.

![Screenshot](screenshot.png "Screenshot")

## License

[MIT](https://choosealicense.com/licenses/mit/)
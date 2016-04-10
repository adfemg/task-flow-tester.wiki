# Loading Available Task Flows
You can use the [[img-load-save/icon-load.png]] icon to launch a dialog to load available task flows.

[[img-load-save/01-load.jpg]]

The `Load from Directory` field is used to determine the starting point for searching task flows relative to the web root (`public_html`) folder of your web application. If you did not follow the best practice to store task flow definitions under (a sub-directory of) the `WEB-INF` folder, you need to change this directory to point to a directory that does contain task flows. If you want to start searching in the web root folder, you need to specify a `/` as value.

If all your task flow definitions are stored in the same folder, as specified in `Load from Directory`, you can uncheck the checkbox `Recurse into Sub-Directories?`. Leave this checkbox checked if you have created subfolders with task flow definitions. 

As there is no runtime API call in ADF to get all bounded task flows in a web application, the task flows are found by SAX parsing all documents with extension `.xml` and then check whether the second element in the document is the `task-flow-definition` element. While SAX parsing is efficient with minimal memory usage (the document is streamed rather than loaded as a whole), and fast (processing is always stopped after the second XML element) it might take a while if you have a deeply nested folder structure with many xml files.

If your web application contains ADF libraries that contain task flows you want to test, then you should check the checkbox `Load from ADF Libraries?`. Loading from ADF libraries is fast and efficient because the `task-flow-registry.xml` files are used to load the task flows. Each ADF Library contains this `task-flow-registry.xml` file which lists the task flow definitions that are present in the ADF library. Note that if a task flow definition is marked as `Library Internal` in the `task-flow-registry.xml`, it will not be loaded. So, if you are missing a task flow you expected to show up after loading from ADF libraries, then check the content of the `task-flow-registry.xml` in the ADF library jar file.

#Auto-Loading Task Flows and Testcases
If you export your task flows and testcases to XML, and you name this file `adf-emg-task-flow-tester.xml` and you store this XML file in the source root directory of your ADF project, then the task flows and testcases defined in this XML file will be auto-loaded when you start the tester. 

If your web application contains ADF libraries, and these libraries also contain an `adf-emg-task-flow-tester.xml` in the root directory of their classpath, then the content of these files are processed as well.

If multiple files contain the same task flow, then the testcases of these task flows will be presented together under the the task flow node in the tree menu. Testcases with the same name are loaded both, they will show up as two entries with the same name in the tree menu. If the XML file contains a task flow definition that no longer exists or cannot be loaded in the context of the web application it will be ignored. If the XML file contains a task flow input parameter that no longer exists in the task flow definition, it will be ignored as well. If a new task flow input parameter has been added that is not yet present in the XML, it will be displayed when the testcase is selected, but of course without a value.

#Exporting Task Flows and Testcases
You can use the [[img-load-save/icon-export.png]] icon to launch a dialog to export task flows and their testcases to XML.

[[img-load-save/02-export.jpg]]

You can either copy and paste (parts of) the XML to an existing export file, or export directly to a new file using the `Export to File...` button.

#Importing Task Flows and Testcases
You can use the [[img-load-save/icon-import.png]] icon to launch a dialog to import task flows and their testcases to XML.

[[img-load-save/03-import.jpg]]

Note that the XML that you provide, must have the following structure:
```xml
<TaskFlowTester xmlns="http://adf.emg.org/tftester">
  <TaskFlow displayName="" taskFlowId=""/>
    <TestCase name="" runAscall="" runInRegion="" stretchLayout="">
      <ParamValueObject name="" className="" valueAsString=""/>
    </TestCase>
  </TaskFlow>
</TaskFlowTester>
```
If the enclosing `<TaskFlowTester>` tags are missing the import will fail. If the XML file contains a task flow definition that no longer exists or cannot be loaded in the context of the web application it will be ignored. If the XML file contains a task flow input parameter that no longer exists in the task flow definition, it will be ignored as well. If a new task flow input parameter has been added that is not yet present in the XML, it will be displayed when the testcase is selected, but of course without a value.

#Adding a Single Task Flow
You can use the [[img-load-save/icon-add.png]] icon to launch a dialog to add a single task flow to the tree menu.

[[img-load-save/04-add.jpg]]

In the `Task Flow Id` field you should enter the fully qualified name of the taskflow. This is of the form `<document path and name>#<local task flow id>`. For example `/WEB-INF/mytask-tf.xml#mytask` Only if the document name (without the .xml extension) is the same as the local task flow id as specified inside the task flow definition, you can omit the # and local task flow id.

The value you enter in `Display Name` will be used in the tree menu and as title when you select the task flow for testing. If you omit the display name, it defaults to the display name as specified against the task flow definition. If the task flow definition display name is not set, it defaults to the local task flow id.

# This is the App Structure
::: mermaid
 graph LR;
 A[Main app folder] --> B[setup.py];
 A --> C[PYTHON app];
 C --> D[init.py];
 C --> E[Controllers]
 C --> F[Views]
 E --> G[MasterControl.py]
 E --> H[WebServer.py]
 E --> I[Models]
 I --> J[ToDoData.py]
 I --> K[SQLiteDBMS.py]
 I --> L[Temp.db]
 I --> M[ToDo.db]
 F --> N[index.html]
 F --> O[ToDo.html]
 F --> P[CSS]
 P --> R[index.css]
 P --> S[ToDo.css]
 F --> Q[JS]
 Q --> T[index.js]
 Q --> U[ToDo.js]
:::

# This is how the app works:
It is important to note that the app structure looks significantly different from the way it works. This happens to conform to the MVC norm, and is enabled using imports and the way the web server inherently works.
::: mermaid
 graph TD;
 A[setup.py] --> B[PIP install];
 B --> C[Python CLI-import ToDo]
 C --> D[ToDo.Start]
 D --> D1[init.py];
 D1 --> E[WebServer.py]
 I[Exit - sys.exit or Ctrl+C] --> E
 E --> E1{running Web server}
 E1 --> G[MasterControl.py - interface b/w server and list]
 G --> E1
 E1 --> F[Views]
 G --> |Modifications to list|J[ToDoData.py - controls the list]
 J --> |Success or error|G
 J --> |Works to convert database to list|K[SQLiteDBMS.py]
 K --> J
 K --> |Write to database during import and export|L[Temp.db - working database]
 L --> K
 M[ToDo.db - Template] --> K
 F --> N[index.html]
 F --> O[ToDo.html]
 V[USER INTERACTION] --> N
 V --> O
 N --> R[index.css]
 O --> S[ToDo.css]
 N --> T[index.js]
 T --> |GET|E1
 E1 --> |POST|T
 O --> U[ToDo.js]
 U --> |GET|E1
 E1 --> |POST|U
:::

> This can be thought of as an oversimplified call stack or callback trace, or whatever it's called

# Now, let's dive into the call stack and see how the app works step by step. [LET'S GO](/Internal-App-DOCS/App-Structure/App-Working-Explanation)
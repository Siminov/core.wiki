An Android library project is a development project that holds shared Android source code and resources. Other Andriod application projects can reference the library project and, at build time, include its compiled sources in their .apk files. Multiple application projects can reference the same library project and any single application project can reference multiple library projects.

Siminov provides mechanism to configure Core for your library projects.

## Steps needs to be followed

- In the <b>Package Explorer</b>, right-click the library project and select <b>Properties</b>.
- In the <b>Properties</b> window, select the Android properties group at left and locate the <b>Library</b> properties at right.
- Select the is Library check box and click <b>Apply</b>.
- Click <b>OK</b> to close the properties window.

![] (https://raw.github.com/Siminov/android-core/doc-resources/github-wiki-resources/setting_up_a_library_project.png "")
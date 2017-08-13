The BurnSoftGeneral Class has a number of Misc Subs and Functions that is mostly used for format strings, numbers, convert, even currently some file operations, which will more then likely be moved to a FSSystem Class.

**NOTE: ALL THE DESCRIPTIONS AS ALSO POSTED IN THE HEADER FILES**

<table>
<tr>
<th>Name</th>
<th>Description</th>
</tr>
<tr>
<td>FCString</td>
<td>This will Fluff/Prep the string for inserting value into a database. It will mostly take out things that can conflict, such as the single qoute</td>
</tr>
<tr>
<td>FCStringXML</td>
<td>This will Fluff/Prep the string for inserting value into a database and XML File.  It will mostly take out things that can conflict, such as the single qoute</td>
</tr>
<tr>
<td>FCLong</td>
<td>This will convert a string into a long value</td>
</tr>
<tr>
<td>getValueFromLongString</td>
<td>This will get the value that is store in a long string. Pass the string, the common seperater, and the ares it should be located at</td>
</tr>
<tr>
<td>CountCharacters</td>
<td>This will return the number of characters in a string</td>
</tr>
<tr>
<td>isNumeric</td>
<td>This will return true if the value is a number, false if it isn't</td>
</tr>
<tr>
<td>formatDate</td>
<td>Format date to mm/dd/yyyy</td>
</tr>
<tr>
<td>formatLongConnectedByDateAndTIme</td>
<td>Pass a Date and Time Stampe and have it returned in a connected format</td>
</tr>
<tr>
<td>formatLongConnectedDateTimeStamp</td>
<td>Get the Current Date and Time Stampe and have it returned in a connected format</td>
</tr>
<tr>
<td>copyFileFromFilePath</td>
<td>Simplify the copy and replace method with overwriteoption</td>
</tr>
<tr>
<td>DeleteFileByPath</td>
<td>Pass the path and file to delete that file</td>
</tr>
<tr>
<td>getCertainFilefromPath</td>
<td>Load all the files in the target path that have a certain type of extension</td>
</tr>
<tr>
<td>getCertainFilesFromDocumentsByExtension</td>
<td>Load all the files in the Local docuemtns directory by a certain extention</td>
</tr>
<tr>
<td>returnFullPathwithFileName</td>
<td>Return Full Path of App Documents with file name attached</td>
</tr>
<tr>
<td>copyFileFrom</td>
<td>Simplify the copy and replace method with overwriteoption</td>
</tr>
<tr>
<td>createDirectoryIfNotExists</td>
<td>Create a directory if it doesn't already exist</td>
</tr>
<tr>
<td>convertBOOLtoString</td>
<td>Convert a boolean value to string Yes or No</td>
</tr>
<tr>
<td>getFileExtensionbyPath</td>
<td>Get the extension of the file from the full path</td>
</tr>
<tr>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
</tr>
</table>
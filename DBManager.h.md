Simple Database operations using SQLITE


<table>
<tr>
<th>Name</th>
<th>Description</th>
</tr>
<tr>
<td>initWithDatabaseFileName</td>
<td>Initialize the database with the file name</td>
</tr>
<tr>
<td>loadDataFromDB</td>
<td>Pass a STL statement to have the data loaded into an Array</td>
</tr>
<tr>
<td>executeQuery</td>
<td>pass a sqlstatement to be executed, usually INSERT,UPDATE, DELETE, etc.</td>
</tr>
<tr>
<td>dbErrors</td>
<td>Translate Errors from SQLITE integer to English</td>
</tr>
<tr>
<td>getDatabasePath</td>
<td>Pass the Database Name to find the Path of the database</td>
</tr>
<tr>
<td>copyDbIfNeeded</td>
<td>Pass the name of the database to see if we need to copy the database from the application directory to the documents directory</td>
</tr>
<tr>
<td>checkDB</td>
<td>Pass the Database name to see if the database is in the path that we need it to be in</td>
</tr>
<tr>
<td>restoreFactoryDB</td>
<td>Retore the Factory Database by deleting the database in the user docs and copying it back over.</td>
</tr>
</table>
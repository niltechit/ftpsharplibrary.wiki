```C#
// Create a FTP client and specify the _host, _username and _password
var client = new FtpClient("_host", "_username", "_password");

// Connect to the server and automatically working FTP default settings
await client.Connect();
// get a list of files directories in the "/exampleDirectory" folder.
await client.GetFileList("/exampleDirectory");

// upload a file
await client.UploadFile(localFilePath, remoteFilePath);

// download the file again
await client.DownloadFile(remoteFilePath, localFilePath);

// delete the file
await client.DeleteFile(remoteFilePath);

// disconnect!
await client.Disconnect();
```
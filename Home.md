// create an FTP client and specify the host, username and password
var client = new FtpClient("_host", "_username", "_password");

// connect to the server and automatically detect working FTP settings
await client.Connect();
// get a list of files directories in the "/exampleDirectory" folder
await client.GetFileList("/exampleDirectory");

// upload a file
await client.UploadFile(localFilePath, remoteFilePath);

// download the file again
await client.DownloadFile(remoteFilePath, localFilePath);

// disconnect! good bye!
await client.Disconnect();
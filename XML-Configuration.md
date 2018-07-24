# Description

This page will detail the structure and supported values for the XML configuration file.

An XML configuration file must be parsed to the script in order to function. If a path to an XML file is not given, it assumes `Settings.xml` exists in the same directory as the script. If `Settings.xml` does not exist, nothing happens.

I have not yet created an XML Schema Definition to validate parsed XML files to the script. This is a task in the project [New features and improvements](https://github.com/codaamok/HyperBackup/projects/2).

I recommend you also read the [HyperBackup process](https://github.com/codaamok/HyperBackup/wiki/HyperBackup-process) wiki page to understand the workflow of the script.

* [\<Settings>](#settings)
* [\<VM>](#vm)
  * [\<BackupRunningOnly>](#backuprunningonly)
  * [\<SkipRemoteVerification>](#skipremoteverification)
  * [\<SkipLocalChecksum>](#skiplocalchecksum)
  * [\<Exclude>](#exclude)
* [\<Applications>](#applications)
* [\<Targets>](#targets)
* [\<Notifications>](#notifications)
* [\<Log>](#log)
* [Example](#example)

## \<Settings>

The root element must be `<Settings>`.

## \<VM>

Child elements of this element configures all or individual virtual machines.

Only one `<VM>` element can have an `id` attribute value of `all`, this node configures all virtual machines. 

An unbounded number `<VM>` elements can occur but each must have a unique `id` attribute. The `id` value must be the unique identifier of the virtual machine. This can be retrieved by running `Get-VM | Select Name,Id` on the Hyper-V host.

Individual `<VM>` nodes take precedence over whatever is configured in `<VM id="all">` node.

#### \<BackupRunningOnly>

Possible values: `True` or `False`

Can be used in the `<VM id="all">` element or in any other unique `<VM>` element.

Use this element to back up individual (or all) virtual machines only if running.

#### \<SkipRemoteVerification>

Possible values: `True` or `False`

Can be used in the `<VM id="all">` element or in any other unique `<VM>` element.

Use this element to exclude individual (or all) virtual machines from checking if local and remote archives match.

#### \<SkipLocalChecksum>

Possible values: `True` or `False`

Can be used in the `<VM id="all">` element or in any other unique `<VM>` element.

Use this element to exclude individual (or all) virtual machines from calculating the checksum of the local archive and creating a corresponding .txt file containing the checksum value. 

#### \<Exclude>

Possible values: `True` or `False`

Can **not** be used in the `<VM id="all">` element, only for `<VM>` elements with unique `id` attributes.

Use this element to exclude individual virtual machines from the backup process.

## \<Applications>

Child elements of this element configures third party application dependencies.

Currently only two third party applications are supported: Rclone and 7zip.

### \<SevenZip>

Child elements of this element configures 7zip.

#### \<Path>

Absolute path to the 7z.exe, for example `C:\Program Files\7-Zip\7z.exe`.

#### \<Password>

Password used to encrypt archives.

#### \<FileExtension>

Configure the file extension of the archives, period not necessary.

## \<Targets>

## \<Notifications>

## \<Log>

## Example

```
<?xml version="1.0"?>

<Settings>

	<VM id="all">
		<BackupRunningOnly>False</BackupRunningOnly>
		<SkipLocalChecksum>False</SkipLocalChecksum>
		<SkipRemoteVerification>False</SkipRemoteVerification>
	</VM>

	<VM id="0fef32bc-ae68-4539-926b-d6a2a0c570f8">
		<SkipLocalChecksum>False</SkipLocalChecksum>
		<SkipRemoteVerification>False</SkipRemoteVerification>
		<Exclude>False</Exclude>
	</VM>

	<VM id="5e775ee9-59de-42b2-a48c-be850adea86f">
		<SkipLocalChecksum>False</SkipLocalChecksum>
		<SkipRemoteVerification>True</SkipRemoteVerification>
		<Exclude>True</Exclude>
	</VM>

	<VM id="dbdcca1e-1f2f-47b6-ab19-30ffb092e224">
		<SkipLocalChecksum>False</SkipLocalChecksum>
		<SkipRemoteVerification>False</SkipRemoteVerification>
		<Exclude>True</Exclude>
	</VM>

	<VM id="7fd15a07-4389-4f47-ba28-bcff11d1b37d">
		<SkipLocalChecksum>False</SkipLocalChecksum>
		<SkipRemoteVerification>False</SkipRemoteVerification>
		<Exclude>True</Exclude>
	</VM>

	<Applications>
		<SevenZip>
			<Path>C:\Program Files\7-Zip\7z.exe</Path>
			<Password>P@$$w0rd!</Password>
			<FileExtension>0</FileExtension>
		</SevenZip>
		<Rclone>
			<Path>C:\rclone\rclone.exe</Path>
		</Rclone>
	</Applications>

	<Targets>
		<Local>
			<Path>C:\Backups</Path>
			<ExportPath>C:\Backups\exported</ExportPath>
			<Retention>1</Retention>
		</Local>
		<Remote RcloneType="b2">
			<RcloneRemoteName>backblaze-b2</RcloneRemoteName>
			<Path>bucket</Path>
			<Retention>6</Retention>
		</Remote>
		<Remote RcloneType="sftp">
			<RcloneRemoteName>myvps</RcloneRemoteName>
			<Path>/folder/</Path>
			<Retention>3</Retention>
		</Remote>
	</Targets>

	<Notifications>
		<Email>
			<Enabled>True</Enabled>
			<SMTPServer>smtp.gmail.com</SMTPServer>
			<SMTPPort>587</SMTPPort>
			<UseSSL>True</UseSSL>
			<From>joe@bloggs.com</From>
			<To>joe@bloggs.com</To>
			<Username>joe@bloggs.com</Username>
			<Password>asdlkasdljh292</Password>
		</Email>
	</Notifications>

	<Log>
		<Path>C:\HyperBackup\Logs</Path>
	</Log>
	
</Settings>
```
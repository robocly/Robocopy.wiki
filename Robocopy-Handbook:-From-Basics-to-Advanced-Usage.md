Robocopy
Introduction

Robocopy (Robust File Copy) is a command-line file management utility included with Microsoft Windows, designed to copy, synchronize, and migrate files and directories between local drives, network shares, and remote storage locations. It provides advanced file copying capabilities that go beyond the standard Windows copy commands, making it particularly useful for system administrators, IT professionals, and infrastructure engineers managing large volumes of data.

The utility supports recursive directory copying, incremental backups, file synchronization, multithreaded transfers, and preservation of file attributes, timestamps, security permissions, and directory structures. Its extensive command-line options allow administrators to control exactly which files are transferred, how existing destination files are handled, and what happens when copying operations encounter errors.

One of the main advantages of Robocopy is its ability to resume interrupted transfers and retry failed operations automatically. This makes it suitable for copying large datasets over unreliable network connections and performing scheduled backup tasks. The /MIR option enables directory mirroring, while /E copies subdirectories, including empty ones. Additional parameters such as /MT improve transfer performance through multithreading, and /LOG records operation details for auditing and troubleshooting.

Robocopy is commonly used for Windows file server migration, NAS data transfers, disaster recovery preparation, automated backup workflows, and synchronization between production and backup storage. It can also preserve NTFS security information when appropriate permissions and destination filesystem capabilities are available.

Because Robocopy operates entirely through command-line parameters, it integrates easily into PowerShell scripts, batch files, Task Scheduler jobs, and enterprise administration workflows. Understanding its options, exit codes, and synchronization behavior helps administrators build reliable and repeatable file management processes.

Robocopy Command Syntax, Parameters, and File Copy Options

Robocopy uses a structured command-line syntax that specifies the source directory, destination directory, file selection pattern, and optional configuration parameters. The general format is:

cmd
robocopy <source> <destination> [file] [options]


The source and destination can be local paths, mapped drives, or UNC network paths. For example, the following command copies an entire directory structure, including empty subdirectories:

cmd
robocopy C:\Data D:\Backup /E


Common Robocopy parameters provide precise control over file transfer operations:

/S copies subdirectories but excludes empty directories.
/E copies all subdirectories, including empty ones.
/COPY:DAT copies file data, attributes, and timestamps.
/COPYALL preserves data, attributes, timestamps, NTFS ACLs, owner information, and auditing information.
/DCOPY:DAT preserves directory data, attributes, and timestamps.
/R:3 limits retries for failed copies to three attempts.
/W:5 sets a five-second delay between retries.
/MT:16 enables 16 concurrent copy threads.
/Z enables restartable mode for interrupted transfers.
/FFT uses FAT-compatible timestamp precision when comparing files.
/LOG:C:\Logs\copy.log writes operation details to a log file.

For network file transfers, administrators can combine multithreading, restartable mode, and logging:

cmd
robocopy \\FileServer\Shared D:\Archive /E /Z /MT:16 /R:3 /W:5 /LOG:C:\Logs\migration.log


When copying sensitive NTFS data, /COPYALL can preserve security metadata, provided the destination supports the required information and the executing account has sufficient privileges. The /SECFIX option can also update security information on existing destination files. Administrators should test permissions and ownership behavior before running large migrations.

Robocopy File Synchronization, Mirroring, and Automated Backup

Robocopy is widely used for directory synchronization, incremental file backups, and Windows file server migration. Its comparison mechanism identifies differences between source and destination directories using file attributes, timestamps, and file sizes. By default, unchanged files are skipped, reducing unnecessary network traffic and processing time.

The /MIR parameter mirrors the source directory structure at the destination. It is equivalent to combining /E and /PURGE, meaning that files and directories existing only in the destination are deleted. This behavior makes mirroring useful for maintaining an exact backup copy, but it also introduces a risk of accidental data deletion.

For example, a basic directory mirroring operation is:

cmd
robocopy C:\Production \\BackupServer\Archive /MIR /COPY:DAT /R:3 /W:5 /LOG:C:\Logs\mirror.log


Before executing destructive synchronization operations, administrators should perform a preview using /L. This displays the planned file operations without actually copying or deleting data:

cmd
robocopy C:\Production \\BackupServer\Archive /MIR /L


For incremental backup workflows that must retain destination-only files, /E is generally more appropriate than /MIR, because it does not purge extra destination content.

Robocopy can also be integrated into Windows Task Scheduler to automate recurring backup jobs. A batch file containing the copy command can run daily, weekly, or at administrator-defined intervals. Using /LOG or /LOG+ provides persistent execution records, while /TEE displays output in the console and writes it to the specified log file.

Administrators should also account for Robocopy exit codes when automating tasks. Codes below 8 generally indicate successful completion, potentially with differences detected or files copied. An exit code of 8 or higher indicates at least one failure. Checking the return code in PowerShell or batch scripts helps distinguish successful synchronization from incomplete transfers and supports reliable backup monitoring.
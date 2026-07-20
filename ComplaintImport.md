<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ComplaintImport</h1>
<h2>Overview</h2>
<ul>
<li><strong>Status:</strong> Enabled</li>
<li><strong>Owner:</strong> sa</li>
<li><strong>Category:</strong> [Uncategorized (Local)]</li>
<li><strong>Databases Used:</strong> N/A</li>
<li><strong>Subsystem(s):</strong> SSIS</li>
<li><strong>Step Count:</strong> 4</li>
<li><strong>Email Notification:</strong> On Failure</li>
<li><strong>Created:</strong> 2020-05-04 15:36:52.093</li>
<li><strong>Last Modified:</strong> 2022-10-28 13:23:52.940</li>
</ul>
<h2>Description</h2>

Map drives, transfer and process the Complaint Import files from Northland to Corp domain, and process files.


<h2>Schedule(s)</h2>

Schedule Name | Enabled | Recurrence | Start Date | End Date
-- | -- | -- | -- | --
ComplaintImport | Yes | Runs once, weekly at 07:30:00 on Sun, Mon, Tue, Wed, Thu, Fri | 2019-03-20 | No end date


<h2>Step Commands</h2>
<p><strong>Step 1 — FileTransfer_UnMapDrive</strong></p>
<pre><code>/FILE "\"\\DFW2-BISQL-001\SSISPackagesProduction\FileTransferUtility\FileTransfer_UnMapDrive.dtsx\"" /CHECKPOINTING OFF /REPORTING E
</code></pre>
<p><strong>Step 2 — FileTransfer_MapDrive</strong></p>
<pre><code>/FILE "\"\\DFW2-BISQL-001\SSISPackagesProduction\FileTransferUtility\FileTransfer_MapDrive.dtsx\"" /CHECKPOINTING OFF /REPORTING E
</code></pre>
<p><strong>Step 3 — FileTransfer_MoveFile</strong></p>
<pre><code>/FILE "\"\\DFW2-BISQL-001\SSISPackagesProduction\FileTransferUtility\FileTransfer_MoveFile.dtsx\"" /CHECKPOINTING OFF /SET "\"\Package.Variables[strProcessName].Value\"";ComplaintImport /REPORTING E
</code></pre>
<p><strong>Step 4 — ComplaintImport</strong></p>
<pre><code>/FILE "\"\\DFW2-BISQL-001\SSISPackagesProduction\ComplaintImport\ComplaintImport.dtsx\"" /CHECKPOINTING OFF /REPORTING E
</code></pre>
<h2>Related Reports</h2></body></html><!--EndFragment-->
</body>
</html>
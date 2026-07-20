<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ARTIVA Monthly Reporting</h1>
<h2>Overview</h2>
<ul>
<li><strong>Status:</strong> Enabled</li>
<li><strong>Owner:</strong> sa</li>
<li><strong>Category:</strong> [Uncategorized (Local)]</li>
<li><strong>Databases Used:</strong> CLIENT_ANALYTICS</li>
<li><strong>Subsystem(s):</strong> SSIS, TSQL</li>
<li><strong>Step Count:</strong> 4</li>
<li><strong>Email Notification:</strong> On Failure</li>
<li><strong>Created:</strong> 2020-08-17 10:58:48.157</li>
<li><strong>Last Modified:</strong> 2025-10-13 09:22:13.070</li>
</ul>
<h2>Description</h2>
<h2>Schedule(s)</h2>

Schedule Name | Enabled | Recurrence | Start Date | End Date
-- | -- | -- | -- | --
rpt_pull_client_envision_disputes_monthly | Yes | Runs once, monthly at 10:00:00 | 2020-08-17 | No end date


<h2>Step Commands</h2>
<p><strong>Step 1 — rpt_pull_client_envision_disputes_monthly</strong></p>
<pre><code>exec dbo.rpt_pull_client_envision_disputes_monthly;
</code></pre>
<p><strong>Step 2 — rpt_pull_client_envision_disputes_monthly_ClientID</strong></p>
<pre><code>exec dbo.rpt_pull_client_envision_disputes_monthly_ClientID;
</code></pre>
<p><strong>Step 3 — sp_INS_client_Southwood_Report_Call_Activity;</strong></p>
<pre><code>EXEC sp_INS_client_Southwood_Report_Call_Activity;
</code></pre>
<p><strong>Step 4 — ClientExport_NCB_SMS_optouts</strong></p>
<pre><code>/FILE "\"\\dfw2-bisql-001\SSISPackagesProduction\ClientExport\ClientExport_NCB.dtsx\"" /CHECKPOINTING OFF /REPORTING E
</code></pre>
<h2>Related Reports</h2></body></html><!--EndFragment-->
</body>
</html>
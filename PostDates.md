<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PostDates</h1>
<h2>Overview</h2>
<ul>
<li><strong>Status:</strong> Enabled</li>
<li><strong>Owner:</strong> sa</li>
<li><strong>Category:</strong> [Uncategorized (Local)]</li>
<li><strong>Databases Used:</strong> CLIENT_ANALYTICS, DW_MSTR_DM, DW_STAGING</li>
<li><strong>Subsystem(s):</strong> SSIS, TSQL</li>
<li><strong>Step Count:</strong> 12</li>
<li><strong>Email Notification:</strong> On Failure</li>
<li><strong>Created:</strong> 2020-05-04 14:48:26.240</li>
<li><strong>Last Modified:</strong> 2024-10-09 19:09:56.847</li>
</ul>
<h2>Description</h2>

File containing the data regarding promises made by accounts as next payment are processed. It backfills missing client IDs and customer IDs, reconciles new postdate records against client/customer data, then rebuilds metrics covering upcoming postdated checks, per-account summaries and future 12 months promises.


<h2>Schedule(s)</h2>

Schedule Name | Enabled | Recurrence | Start Date | End Date
-- | -- | -- | -- | --
PostDates - Daily | Yes | Runs every 20 minutes, daily, between 07:40:00 and 10:00:10 | 2019-12-20 | No end date


<h2>Step Commands</h2>
<p><strong>Step 1 — FileTransfer_UnMapDrive</strong></p>
<pre><code>/FILE "\"\\DFW2-BISQL-001\SSISPackagesProduction\FileTransferUtility\FileTransfer_UnMapDrive.dtsx\"" /CHECKPOINTING OFF /REPORTING E
</code></pre>
<p><strong>Step 2 — FileTransfer_MapDrive</strong></p>
<pre><code>/FILE "\"\\DFW2-BISQL-001\SSISPackagesProduction\FileTransferUtility\FileTransfer_MapDrive.dtsx\"" /CHECKPOINTING OFF /REPORTING E
</code></pre>
<p><strong>Step 3 — PostDates</strong></p>
<pre><code>/FILE "\"\\DFW2-BISQL-001\SSISPackagesProduction\PostDates\PostDates.dtsx\"" /CHECKPOINTING OFF /REPORTING E
</code></pre>
<p><strong>Step 4 — missing FACS postdates</strong></p>
<pre><code>drop table if exists #temp_pstdt   select h.*, c.CUSTOMER_ID CustomerId, c.CLIENT_ID ClientId, c.LIST_DATE ListDate      into #temp_pstdt  from TBL_Customer_PostDates_History h with (nolock)  	left join LU_CUSTOMER c on c.customer_id = h.CUSTOMER_ID  	left join LU_CLIENT cl on cl.client_id =  h.CLIENT_ID  where cast(h.IMPORT_DATE as date) = cast(getdate() as date)  	and c.customer_id is not null  	and cl.client_id is null   if exists (select 1 from #temp_pstdt)  begin    	update h   	set CLIENT_ID = t.CLIENTID,  		CUSTOMER_ID = t.CUSTOMERID  	from #temp_pstdt t  		join TBL_Customer_PostDates_History h on h.CUSTOMER_ID = t.CustomerId   	where h.IMPORT_DATE &gt;= '2024-01-01'  		and (h.CLIENT_ID is null   		 or trim(h.CLIENT_ID) = '')   end
</code></pre>
<p><strong>Step 5 — CLIENT_ANALYTICS..usp_Insert_Tbl_PostDates_Snapshot</strong></p>
<pre><code>EXEC usp_Insert_Tbl_PostDates_Snapshot;
</code></pre>
<p><strong>Step 6 — usp_Insert_RPT_Postdate_12Mth</strong></p>
<pre><code>EXEC [dbo].[usp_Insert_RPT_Postdate_12Mth];
</code></pre>
<p><strong>Step 7 — Report_ins_RevenuePDCReport</strong></p>
<pre><code>EXEC Report_ins_RevenuePDCReport;
</code></pre>
<p><strong>Step 8 — RPT MTD Revenue PDC Budget</strong></p>
<pre><code>EXEC [dbo].[rpt_MTD_Revenue_PDC_Budget]
</code></pre>
<p><strong>Step 9 — usp_Insert_RPT_POSTDATED_CHECKS</strong></p>
<pre><code>EXEC [dbo].[usp_Insert_RPT_POSTDATED_CHECKS];
</code></pre>
<p><strong>Step 10 — usp_Insert_RPT_Promise_Summary</strong></p>
<pre><code>exec usp_Insert_RPT_Promise_Summary;
</code></pre>
<p><strong>Step 11 — usp_Insert_RPT_POSTDATED_CHECKS_UNIQUE_ACCTS</strong></p>
<pre><code>EXEC [dbo].[usp_Insert_RPT_POSTDATED_CHECKS_UNIQUE_ACCTS];
</code></pre>
<p><strong>Step 12 — usp_Insert_RPT_Postdate_25Mth_USBank</strong></p>
<pre><code>exec usp_Insert_RPT_Postdate_25Mth_USBank;
</code></pre>
<h2>Related Reports</h2>

[PostDates](https://app.powerbi.com/groups/22c66a94-0780-4c24-ab79-33fef94a9153/reports/31ae29e9-f077-49b3-bfcf-ce2128f551bc/ReportSection65923f0b0374a0504ebe?experience=power-bi)
</body></html><!--EndFragment-->
</body>
</html>
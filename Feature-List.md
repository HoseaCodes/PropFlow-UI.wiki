
<h2><strong>Airbnb Profit Optimization System – Feature List</strong></h2>
<h3><strong>1. Core Features</strong></h3>
<h4><strong>Weekly Report Generation</strong></h4>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Cron job runs every Monday at 9am</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Fetches latest guest reviews (manual input or automated in future)</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Sends review data to OpenAI for NLP analysis</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Calculates weekly occupancy and rate stats</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Stores a summary + improvement recommendations in MongoDB</p>
</li>
</ul>
<h4><strong>Guest Review Analysis (OpenAI-Powered)</strong></h4>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Aggregates guest review content</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Extracts:</p>
<ul>
<li>
<p>Sentiment (positive/neutral/negative)</p>
</li>
<li>
<p>Common themes (e.g., cleanliness, check-in)</p>
</li>
<li>
<p>Suggested improvements (e.g., clarify instructions, upgrade WiFi)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>2. Backend Features</strong></h3>
<h4><strong>Express API Endpoints</strong></h4>
<ul>
<li>
<p><code inline="">GET /api/reports/latest</code></p>
<ul>
<li>
<p>Returns the most recent report</p>
</li>
</ul>
</li>
<li>
<p><code inline="">POST /api/reports/:id/email</code></p>
<ul>
<li>
<p>Sends selected report to a given email address</p>
</li>
</ul>
</li>
</ul>
<h4><strong>Database Models (MongoDB)</strong></h4>
<ul>
<li>
<p><code inline="">WeeklyReport</code>:</p>
<ul>
<li>
<p><code inline="">createdAt</code></p>
</li>
<li>
<p><code inline="">avgOccupancy</code></p>
</li>
<li>
<p><code inline="">avgRate</code></p>
</li>
<li>
<p><code inline="">guestReviewSummary</code></p>
</li>
<li>
<p><code inline="">recommendations[]</code></p>
</li>
</ul>
</li>
</ul>
<h4><strong>Email Integration (Nodemailer)</strong></h4>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Sends the weekly report to a host’s email address</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Email includes:</p>
<ul>
<li>
<p>Review summary</p>
</li>
<li>
<p>Actionable suggestions in list format</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>3. Frontend Features (Angular on Vercel)</strong></h3>
<h4><strong>Dashboard</strong></h4>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> View most recent report with:</p>
<ul>
<li>
<p>Weekly stats (occupancy %, avg rate)</p>
</li>
<li>
<p>Guest review summary</p>
</li>
<li>
<p>Recommendations</p>
</li>
</ul>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> "Email me this report" button</p>
<ul>
<li>
<p>Sends API request to trigger email</p>
</li>
</ul>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Loading and error states</p>
</li>
</ul>
<h4><strong>User Flow</strong></h4>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Host logs in or accesses dashboard</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Sees most recent insights at a glance</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Clicks to receive a PDF or email summary</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Uses suggestions to improve listing or service</p>
</li>
</ul>
<hr>
<h3><strong>4. Admin &amp; Operations</strong></h3>
<h4><strong>Scheduler (Node Cron)</strong></h4>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Automates weekly report generation</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Option to retry failed jobs or store logs</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Admin override to trigger report manually (future)</p>
</li>
</ul>
<h4><strong>Deployment</strong></h4>
<ul>
<li>
<p>Backend:</p>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> EC2 deployment with PM2 or Docker</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> NGINX reverse proxy and SSL</p>
</li>
</ul>
</li>
<li>
<p>Frontend:</p>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Vercel hosting</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <code inline="">.env.production</code> for API base URL</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>5. Optional / Stretch Features</strong></h3>

Feature | Description | Status
-- | -- | --
PDF Export | Generate downloadable PDF version of the report | [ ]
Multi-Property Support | Filter insights per listing | [ ]
Auto Data Ingestion | Pull guest reviews automatically via Airbnb scraping/API | [ ]
User Auth | Login with email/password or Google OAuth | [ ]
Admin Panel | View all reports, rerun job manually | [ ]
SMS Alerts | Text-based notifications for critical insights | [ ]
A/B Testing Engine | Compare report-driven changes with outcomes | [ ]


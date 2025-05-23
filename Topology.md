<hr>
<h2><strong>System Topology (High-Level Overview)</strong></h2>
<pre><code>             +-------------------+
             |     End Users     |
             | (Airbnb Hosts)    |
             +--------+----------+
                      |
                      v
         +------------+-------------+
         |      Angular Frontend    |  (Hosted on Vercel)
         |  - Weekly Report UI      |
         |  - Dashboard + Charts    |
         |  - Email trigger button  |
         +------------+-------------+
                      |
        HTTPS (API Calls) | 
                      v
         +------------+-------------+
         |   Node.js + Express API  |  (Hosted on EC2)
         |  - REST API              |
         |  - Business Logic        |
         |  - Cron Jobs (weekly)    |
         +------------+-------------+
                      |
    +-----------------+-----------------+
    |                                   |
    v                                   v
+-----------+                    +-------------------+
| MongoDB   |  (Atlas or EC2)   |   OpenAI API       |
| - Bookings                     | - Review analysis |
| - Weekly Reports               | - Suggestions     |
| - Property Data                +-------------------+
| - Operational Costs            |
+-----------+-------------------+
            |
            v
     +------+-------------------------+
     |   Nodemailer / Mailgun / SES   | (Transactional Emails)
     |   - Sends weekly report email  |
     +-------------------------------+
</code></pre>
<hr>
<h2><strong>Deployment Notes</strong></h2>
<ul>
<li>
<p><strong>Frontend</strong>: Deployed to <strong>Vercel</strong></p>
<ul>
<li>
<p>Environment variables for API base URL</p>
</li>
<li>
<p>Fetches weekly reports and user preferences</p>
</li>
</ul>
</li>
<li>
<p><strong>Backend (API + Scheduler)</strong>: Deployed to <strong>EC2</strong></p>
<ul>
<li>
<p>Uses <strong>PM2</strong> or <strong>Docker</strong> for uptime</p>
</li>
<li>
<p><strong>Node Cron</strong> triggers report generation weekly</p>
</li>
<li>
<p>Makes outbound requests to <strong>OpenAI</strong></p>
</li>
</ul>
</li>
<li>
<p><strong>Database</strong>: Use <strong>MongoDB Atlas</strong> for easier scaling + reliability</p>
</li>
<li>
<p><strong>AI Layer</strong>: Uses <strong>OpenAI GPT-4</strong> via API (can later replace with fine-tuned local model)</p>
</li>
<li>
<p><strong>Email Service</strong>: Use <strong>Nodemailer</strong> with SMTP (Gmail for dev, Mailgun or SES in prod)</p>
</li>
</ul>
<hr>
<h2>Optional Extensions</h2>

Component | Description
-- | --
Google Calendar Sync | Sync calendar for availability and marketing timing
Stripe / RevenueCat | Handle payments for subscription plans
Firebase Auth | Replace or enhance login with email/social login
Analytics (PostHog, LogRocket) | Track usage and improve retention
Caching Layer (Redis) | Speed up frequent data reads for AI Copilot queries

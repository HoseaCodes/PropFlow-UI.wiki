<h2><strong>Modular Expansion Plan</strong></h2>

Phase | Module | Objective | Dependencies | Est. Time
-- | -- | -- | -- | --
Phase 1 | Core System | Weekly reports, OpenAI review analysis, email delivery, Angular dashboard | None (MVP already scoped) | 1–2 weeks
Phase 2 | Host Context Profiles | Store property metadata, cost inputs, host-defined goals | Backend models, basic UI form | 2–3 days
Phase 3 | Dynamic Pricing Engine | Recommend price changes using historical occupancy + competitor rates | AirDNA API or dummy logic | 3–5 days
Phase 4 | Occupancy Forecasting | Show future risk periods based on current bookings | Time-series logic (moving avg) | 3–5 days
Phase 5 | Amenity ROI Evaluator | Suggest upgrades that historically boost revenue | Reviews + booking correlation | 3–5 days
Phase 6 | Dashboard Expansion | Heatmap calendar, profit/cost trendline, theme-based feedback charts | Needs Phase 2–5 data | 1–2 weeks
Phase 7 | Calendar Sync & Messaging | Google Calendar API, automated message templates | Google API integration | 1 week
Phase 8 | AI Host Copilot | Natural language Q&A with host data (e.g., “Why was March bad?”) | OpenAI memory/context chaining | 2–3 weeks
Phase 9 | User Auth & Multi-Property Support | Enable multiple users and properties per account | DB restructuring, auth layer | 1 week


<hr>
<h2><strong>Combined Feature Tracker (Grouped by Domain)</strong></h2>
<h3><strong>A. Data Modeling &amp; Context</strong></h3>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Store weekly reports</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Create <code inline="">Property</code> model</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Create <code inline="">OperationalCost</code> model</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Create <code inline="">HostPreferences</code> model</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Connect each report to a property/host</p>
</li>
</ul>
<h3><strong>B. NLP Review Analyzer (OpenAI)</strong></h3>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Analyze reviews with OpenAI</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Extract themes and suggestions</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Map guest sentiment trends over time</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Visualize frequent complaint categories</p>
</li>
</ul>
<h3><strong>C. Occupancy &amp; Pricing</strong></h3>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Store current occupancy + rate</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Generate future occupancy forecasts</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Recommend dynamic price changes</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Flag dates for discounts/promos</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Show pricing calendar in frontend</p>
</li>
</ul>
<h3><strong>D. Cost &amp; ROI Tracking</strong></h3>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Track operational costs per week</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Calculate weekly net profit</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Recommend cost-cutting strategies</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Suggest amenities with high ROI</p>
</li>
</ul>
<h3><strong>E. Frontend UI/UX</strong></h3>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Dashboard: summary + email button</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Weekly insights: occupancy, rate, feedback</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Calendar heatmap view</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Cost vs profit chart</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> NLP insights chart (bar/word cloud)</p>
</li>
</ul>
<h3><strong>F. Automations</strong></h3>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Node Cron weekly report generation</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Auto price adjustments (based on rules)</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Google Calendar sync</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Scheduled check-in/reminder messages</p>
</li>
</ul>
<h3><strong>G. AI Copilot</strong></h3>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Natural language question interface</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> “Why did bookings drop?” summary</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> “What’s my pricing sweet spot?”</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> “What upgrades should I make?”</p>
</li>
</ul>
<h3><strong>H. System Features</strong></h3>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Multi-property hosting</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Email/password login or OAuth</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Admin dashboard to trigger jobs</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Error monitoring &amp; job retry system</p>
</li>
</ul>
<hr>
<h2>Deliverables (Optional)</h2>
<p>Would you like:</p>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> This in <strong>Notion format</strong> (Kanban or Timeline view)?</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> A <strong>Trello board export</strong> or GitHub Project board?</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> The initial <strong>Phase 2 &amp; Phase 3 boilerplate code</strong> to start expanding?</p>
</li>
</ul>

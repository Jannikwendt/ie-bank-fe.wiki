Requirements-&-Design-Document

<html>
<body>
<!--StartFragment--><h2 data-start="401" data-end="463">🧠 Requirements &amp; Design Document (Assignment 1 – Retakers)</h2>
<h3 data-start="465" data-end="480">1. Overview</h3>
<p data-start="481" data-end="728">The IE Bank system is a web app that allows users to create and manage bank accounts. In this assignment, new features must be implemented, technical debt resolved, and the app deployed to a UAT environment on Azure using GitHub Actions and Bicep.</p>
<hr data-start="730" data-end="733">
<h3 data-start="735" data-end="765">2. Functional Requirements</h3>
<ul data-start="766" data-end="997">
<li data-start="766" data-end="809">
<p data-start="768" data-end="809">A homepage must display when visiting <code data-start="806" data-end="809">/</code></p>
</li>
<li data-start="810" data-end="867">
<p data-start="812" data-end="867">A button on the homepage must open the <code data-start="851" data-end="862">/accounts</code> view</p>
</li>
<li data-start="868" data-end="930">
<p data-start="870" data-end="930">A <code data-start="872" data-end="881">country</code> field must be added to the "Create Account" form</p>
</li>
<li data-start="931" data-end="997">
<p data-start="933" data-end="997">The backend must store and return the <code data-start="971" data-end="980">country</code> for each account</p>
</li>
</ul>
<hr data-start="999" data-end="1002">
<h3 data-start="1004" data-end="1038">3. Non-Functional Requirements</h3>
<ul data-start="1039" data-end="1312">
<li data-start="1039" data-end="1102">
<p data-start="1041" data-end="1102">GitHub Flow with feature branches and pull requests to <code data-start="1096" data-end="1102">main</code></p>
</li>
<li data-start="1103" data-end="1139">
<p data-start="1105" data-end="1139">GitHub Actions for CI/CD workflows</p>
</li>
<li data-start="1140" data-end="1183">
<p data-start="1142" data-end="1183">Bicep files for infrastructure deployment</p>
</li>
<li data-start="1184" data-end="1237">
<p data-start="1186" data-end="1237"><code data-start="1186" data-end="1204">.env.development</code> for local and <code data-start="1219" data-end="1229">.env.uat</code> for UAT</p>
</li>
<li data-start="1238" data-end="1312">
<p data-start="1240" data-end="1312">Monitoring with Azure Application Insights <em data-start="1283" data-end="1312">(postponed to Assignment 2)</em></p>
</li>
</ul>
<hr data-start="1314" data-end="1317">
<h3 data-start="1319" data-end="1346">4. GitHub Flow Strategy</h3>
<ul data-start="1347" data-end="1516">
<li data-start="1347" data-end="1387">
<p data-start="1349" data-end="1387">Branches: <code data-start="1359" data-end="1365">main</code>, <code data-start="1367" data-end="1378">feature/*</code>, <code data-start="1380" data-end="1387">fix/*</code></p>
</li>
<li data-start="1388" data-end="1439">
<p data-start="1390" data-end="1439">Developers work in branches, submit PRs to <code data-start="1433" data-end="1439">main</code></p>
</li>
<li data-start="1440" data-end="1475">
<p data-start="1442" data-end="1475">UAT is triggered on PRs to <code data-start="1469" data-end="1475">main</code></p>
</li>
<li data-start="1476" data-end="1516">
<p data-start="1478" data-end="1516">Dev is triggered on all other branches</p>
</li>
</ul>
<p data-start="1518" data-end="1546"><strong data-start="1518" data-end="1546">Branch Protection Rules:</strong></p>
<ul data-start="1547" data-end="1634">
<li data-start="1547" data-end="1594">
<p data-start="1549" data-end="1594"><code data-start="1549" data-end="1555">main</code> must require pull requests for changes</p>
</li>
<li data-start="1595" data-end="1634">
<p data-start="1597" data-end="1634">Optional: require review before merge</p>
</li>
</ul>
<hr data-start="1636" data-end="1639">
<h3 data-start="1641" data-end="1664">5. Testing Strategy</h3>
<ul data-start="1665" data-end="1838">
<li data-start="1665" data-end="1698">
<p data-start="1667" data-end="1698">Unit tests on API logic (Flask)</p>
</li>
<li data-start="1699" data-end="1792">
<p data-start="1701" data-end="1733">Functional tests on endpoints:</p>
<ul data-start="1736" data-end="1792">
<li data-start="1736" data-end="1755">
<p data-start="1738" data-end="1755"><code data-start="1738" data-end="1753">GET /accounts</code></p>
</li>
<li data-start="1758" data-end="1778">
<p data-start="1760" data-end="1778"><code data-start="1760" data-end="1776">POST /accounts</code></p>
</li>
<li data-start="1781" data-end="1792">
<p data-start="1783" data-end="1792"><code data-start="1783" data-end="1790">GET /</code></p>
</li>
</ul>
</li>
<li data-start="1793" data-end="1838">
<p data-start="1795" data-end="1838">Tests executed via GitHub Actions workflows</p>
</li>
</ul>
<hr data-start="1840" data-end="1843">
<h3 data-start="1845" data-end="1882">6. Architecture Diagram (Logical)</h3>
<pre class="overflow-visible!" data-start="1884" data-end="2054"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">pgsql</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Frontend (Vue.js)
       ↓ REST API
Backend (Flask + SQLAlchemy)
       ↓
</span><span><span class="hljs-keyword">Database</span></span><span> (PostgreSQL </span><span><span class="hljs-keyword">on</span></span><span> Azure)

Infra </span><span><span class="hljs-keyword">as</span></span><span> Code → Bicep + Azure CLI
CI/CD → GitHub Actions
</span></span></code></div></div></pre>
<hr data-start="2056" data-end="2059">
<h3 data-start="2061" data-end="2080">7. Environments</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Env | Trigger | Purpose
-- | -- | --
Dev | Any non-main branch | Local testing
UAT | PR to main | User Acceptance Testing

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="2325" data-end="2328">
<h3 data-start="2330" data-end="2353">8. Folder Structure</h3>
<pre class="overflow-visible!" data-start="2354" data-end="2481"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>ie-bank-fe/
  └── src/views/HomeView.vue
ie-bank-be/
  └── iebank_api/routes/account.py
ie-bank-infra/
  └── main.bicep
</span></span></code></div></div></pre>
<hr data-start="2483" data-end="2486">
<h3 data-start="2488" data-end="2509">9. Completed Work</h3>
<ul data-start="2511" data-end="2747">
<li data-start="2511" data-end="2549">
<p data-start="2513" data-end="2549">✅ Frontend cloned, built, and served</p>
</li>
<li data-start="2550" data-end="2593">
<p data-start="2552" data-end="2593">✅ Backend cloned, configured, and started</p>
</li>
<li data-start="2594" data-end="2641">
<p data-start="2596" data-end="2641">✅ Config file updated with <code data-start="2623" data-end="2641">ProductionConfig</code></p>
</li>
<li data-start="2642" data-end="2683">
<p data-start="2644" data-end="2683">✅ Verified working endpoint <code data-start="2672" data-end="2683">/accounts</code></p>
</li>
<li data-start="2684" data-end="2724">
<p data-start="2686" data-end="2724">🔜 Frontend features and test coverage</p>
</li>
<li data-start="2725" data-end="2747">
<p data-start="2727" data-end="2747">🔜 Deployment to UAT</p></li></ul><!--EndFragment-->
</body>
</html>

<html>
<body>
<h1>🛠️ <strong>RallyHelper – Troubleshooting Guide</strong></h1>
<p>If RallyHelper isn’t working as expected, the cause is almost always:</p>
<ul>
<li>addon conflicts</li>
<li>overwritten global Lua functions</li>
<li>blocked chat/yell events</li>
<li>missing confirmations in the sync channel</li>
</ul>
<p>This guide helps you diagnose and fix the most common issues quickly.</p>
<hr>
<h1>⚠️ <strong>1. Timers are not syncing</strong></h1>
<h3><strong>Symptoms</strong></h3>
<ul>
<li><code>/rally request</code> shows nothing</li>
<li>No <code>TIMER_*</code> messages appear</li>
<li>Timers stay on “ready”</li>
<li>Other players have different timers</li>
</ul>
<h3><strong>Causes</strong></h3>
<ul>
<li>Not enough RallyHelper users online</li>
<li>Not enough confirmations (needs <strong>5</strong> for sync timers)</li>
<li>Conflicting addons blocking chat events</li>
</ul>
<h3><strong>Fix</strong></h3>
<ul>
<li>Ensure at least <strong>2–5 RallyHelper users</strong> are online</li>
<li>Disable conflicting addons (see list below)</li>
<li>Rejoin the channel:</li>
</ul>
<pre><code>/leave RallyHelper
/join RallyHelper
</code></pre>
<hr>
<h1>⚠️ <strong>2. RallyHelper does not detect yells (Ony/Nef/WB)</strong></h1>
<h3><strong>Symptoms</strong></h3>
<ul>
<li>You were in SW/OG during a buff drop</li>
<li>You saw the yell</li>
<li>RallyHelper did not update</li>
</ul>
<h3><strong>Causes</strong></h3>
<ul>
<li>Another addon intercepted <code>CHAT_MSG_MONSTER_YELL</code></li>
<li>Global <code>string.*</code> functions were overwritten</li>
<li>LazyPig or GetHead modified the environment</li>
</ul>
<h3><strong>Fix</strong></h3>
<p>Disable the following addons one by one:</p>
<ul>
<li><strong>LazyPig</strong></li>
<li><strong>GetHead</strong></li>
<li><strong>PizzaWorldBuffs (PWB)</strong></li>
<li>Any addon modifying chat filters or string functions</li>
</ul>
<p><strong>SuperWoW / SuperWoWAPI is fully compatible.</strong></p>
<hr>
<h1>⚠️ <strong>3. RallyHelper shows “ready” even though you got the buff</strong></h1>
<h3><strong>Cause</strong></h3>
<p>RallyHelper only stores <strong>confirmed</strong> events:</p>
<ul>
<li>Yell events → need <strong>2 confirmations</strong></li>
<li>Sync events → need <strong>5 confirmations</strong></li>
</ul>
<p>If you were alone → no confirmation → no timer.</p>
<h3><strong>Fix</strong></h3>
<p>Test with a second client or another RallyHelper user.</p>
<hr>
<h1>⚠️ <strong>4. Unconfirmed events do not appear</strong></h1>
<h3><strong>Cause</strong></h3>
<p>RallyHelper does <strong>not</strong> show unconfirmed events if <strong>you</strong> are the sender.<br>
This prevents confusion.</p>
<h3><strong>Fix</strong></h3>
<p>Have another player send the event.</p>
<hr>
<h1>⚠️ <strong>5. DMF is not detected</strong></h1>
<h3><strong>Causes</strong></h3>
<ul>
<li>DMF NPC names modified by localization addons</li>
<li>Gossip or merchant events blocked</li>
<li>LazyPig or GetHead interfering</li>
</ul>
<h3><strong>Fix</strong></h3>
<ul>
<li>Disable conflicting addons</li>
<li>Interact with the NPC again</li>
<li>Move slightly and reopen gossip</li>
</ul>
<p><strong>SuperWoW / SuperWoWAPI does not cause issues.</strong></p>
<hr>
<h1>⚠️ <strong>6. Minimap button missing or stuck</strong></h1>
<h3><strong>Fix</strong></h3>
<p>Reset UI:</p>
<pre><code>/rally reset
</code></pre>
<p>Or delete the SavedVariables file:</p>
<pre><code>WTF/Account/&lt;Name&gt;/SavedVariables/RallyHelper.lua
</code></pre>
<hr>
<h1>⚠️ <strong>7. RallyHelper breaks after installing another addon</strong></h1>
<h3><strong>Known conflicting addons</strong></h3>

Addon | Problem
-- | --
LazyPig | Replaces global string.*, chat filters, event hooks
GetHead | Hooks yell events and modifies message flow
PizzaWorldBuffs (PWB) | Intercepts buff events, modifies channel logic
Old buff trackers | Often override string.lower or string.find


<p><strong>SuperWoW does not overwrite global functions and is safe.</strong></p>
<hr>
<h1>⚠️ <strong>8. RallyHelper channel missing</strong></h1>
<h3><strong>Fix</strong></h3>
<p>Join manually:</p>
<pre><code>/join RallyHelper
</code></pre>
<p>Check channel list:</p>
<pre><code>/chatlist
</code></pre>
<hr>
<h1>⚠️ <strong>9. UI does not update after confirmed events</strong></h1>
<h3><strong>Fix</strong></h3>
<ul>
<li><code>/reload</code></li>
<li>Disable conflicting addons</li>
<li>Ensure enough confirmations were received</li>
</ul>
<hr>
<h1>🧪 <strong>10. How to test RallyHelper properly</strong></h1>
<p>For reliable testing:</p>
<ul>
<li>Use <strong>two clients</strong></li>
<li>Disable <strong>LazyPig, PWB, GetHead</strong></li>
<li>Keep <strong>SuperWoW / SuperWoWAPI enabled</strong></li>
<li>Send fake events manually</li>
<li>Use <code>/rally request</code></li>
<li>Confirm with <strong>2–5 independent senders</strong></li>
</ul>
<hr>
<h1>❤️ <strong>Final Note</strong></h1>
<p>RallyHelper is designed to be:</p>
<ul>
<li>safe</li>
<li>lightweight</li>
<li>transparent</li>
<li>resistant to manipulation</li>
</ul>
<p>But it cannot protect itself from addons that <strong>rewrite global Lua functions</strong>.</p>
<p>If something behaves strangely:</p>
<p>👉 <strong>Disable LazyPig, GetHead, PWB</strong>  <br>
👉 <strong>Keep SuperWoW enabled — it is safe</strong>  <br>
👉 <strong>Relog and test again</strong></p>
<hr>

</body></html><!--EndFragment-->
</body>
</html>
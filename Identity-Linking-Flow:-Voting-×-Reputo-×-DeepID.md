<html><head></head><body><h1>Identity Linking Flow: Voting × Reputo × DeepID</h1>
<p>A user authenticated in Voting grants consent for Reputo to access their DeepID profile. Reputo later retrieves that profile data in a deferred M2M batch job.</p>

Service | Role
-- | --
Voting | Voting platform, independent auth, no DeepID integration
DeepID | OAuth 2.0 auth server + resource server (Ory Hydra)
Reputo | OAuth consent client + M2M batch processor


<hr>
<h2>Flow</h2>
<p><strong>1. Voting → Reputo</strong> — User clicks "share credentials". Voting redirects to Reputo with <code>voting_user_id</code> as a URL param. Reputo stores it in server-side session (unverified).</p>
<p><strong>2. Reputo → DeepID (login)</strong> — Reputo initiates an OAuth authorisation code flow. User logs into DeepID.</p>
<p><strong>3. Identity binding</strong> — On the auth callback, Reputo resolves the DeepID subject, writes <code>voting_user_id</code> to the user's DeepID profile, and persists the <code>voting_user_id → DeepID subject</code> mapping locally.</p>
<p><strong>4. Consent</strong> — Reputo initiates a consent request with the required scopes. User sees DeepID's consent page with Reputo as the named client and grants consent. Reputo does <strong>not</strong> store the access token — the consent record in DeepID is the durable artefact.</p>
<p><strong>5. Deferred M2M batch</strong> — At computation time, Reputo authenticates to DeepID with its own client credentials, supplies a subject identifier, and requests profile data. DeepID checks for a valid consent grant for that subject + Reputo client ID before returning data. Reputo joins results against its <code>voting_user_id → subject</code> mapping.</p>
<hr>
<h2>Open questions</h2>
<h3>Voting</h3>
<ul>
<li>Can Voting sign the redirect payload (HMAC + short TTL) so Reputo can verify <code>voting_user_id</code> wasn't forged?</li>
<li>Is <code>voting_user_id</code> stable and unique for the lifetime of the batch? Can it be recycled?</li>
<li>Where should the user land after consent completes — back in the Voting UI?</li>
</ul>
<h3>DeepID</h3>
<ul>
<li>Consent-gated M2M is not standard Hydra behaviour. Does a custom resource server endpoint need to be built to enforce it?</li>
<li>What is the consent grant retention period? Will grants still be valid if the batch runs weeks later?</li>
<li>Does DeepID have an extensible attribute on the user schema to store <code>voting_user_id</code>, or does one need adding?</li>
<li>What scopes map to the profile attributes Reputo needs? Who defines them?</li>
</ul>
<h3>Reputo</h3>
<ul>
<li>What happens if the same <code>voting_user_id</code> or DeepID subject appears in the flow a second time with a different counterpart? Uniqueness constraints need to be defined.</li>
<li>Are the batch job's data requirements finalised? Scopes must be locked before the consent UX is built.</li>
<li>How does the batch handle a subject whose consent is missing, expired, or revoked — skip, flag, or abort?</li>
</ul>
<hr>
<h2>Required changes</h2>
<h3>Voting</h3>
<ul>
<li>Add redirect entry point passing <code>voting_user_id</code> (ideally HMAC-signed with TTL).</li>
<li>Define post-consent <code>redirect_uri</code>.</li>
</ul>
<h3>DeepID</h3>
<ul>
<li>Register Reputo as an OAuth client with agreed scopes.</li>
<li>Add <code>voting_user_id</code> to user profile schema.</li>
<li>Build consent-gated M2M profile endpoint (non-standard — needs custom work).</li>
<li>Document consent grant retention policy.</li>
</ul>
<h3>Reputo</h3>
<ul>
<li>Inbound redirect handler: validate <code>voting_user_id</code>, store in session.</li>
<li>OAuth auth code flow against DeepID (login + callback).</li>
<li>On callback: write <code>voting_user_id</code> to DeepID profile, persist mapping, enforce one-to-one uniqueness.</li>
<li>Initiate consent request, handle redirect to consent page.</li>
<li>M2M batch job: client credentials auth, profile fetch per subject, graceful handling of missing/revoked consent.</li>
</ul></body></html>
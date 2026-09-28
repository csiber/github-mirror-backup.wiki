<html>
<body>
<!--StartFragment--><html><head></head><body><h1>GitHub Authentication</h1><p>GitHub Mirror Backup uses <strong>two separate authentication mechanisms</strong>:</p>
Purpose | Authentication
-- | --
Repository discovery | GitHub Personal Access Token
Git repository transfer | SSH key

<p>This separation is intentional. The Personal Access Token is used only for the GitHub API, while Git itself communicates with GitHub through SSH.</p><h2>1. Create a GitHub Personal Access Token</h2><p>The script needs an access token to query the repositories available to the authenticated account.</p><p>A <strong>GitHub Classic Personal Access Token</strong> can be used for this purpose.</p><p>The token must be able to read the repositories you want to back up.</p><p>For a classic token, the <code inline="">repo</code> scope provides access to private repositories.</p><blockquote><p>Never put the token directly into the backup script.</p></blockquote><p>Store it in a separate file instead.</p><h2>2. Store the token</h2><p>Create the configuration directory:</p><pre><code class="language-bash">mkdir -p ~/.config/github
chmod 700 ~/.config/github
</code></pre><p>Create the token file:</p><pre><code class="language-bash">nano ~/.config/github/token
</code></pre><p>Put the token into the file as a single line.</p><p>Then restrict the file permissions:</p><pre><code class="language-bash">chmod 600 ~/.config/github/token
</code></pre><p>The resulting layout should look like:</p><pre><code class="language-text">~/.config/github/
└── token
</code></pre><p>The backup script reads this file automatically.</p><h2>3. Configure SSH</h2><p>Git operations use SSH rather than HTTPS.</p><p>The machine running the backup therefore needs an SSH key registered with GitHub.</p><p>Check whether a key already exists:</p><pre><code class="language-bash">ls -la ~/.ssh/
</code></pre><p>Common key types include:</p><pre><code class="language-text">id_ed25519
id_ed25519.pub
</code></pre><p>If necessary, create a new Ed25519 key:</p><pre><code class="language-bash">ssh-keygen -t ed25519 -C "github-backup"
</code></pre><p>Do not put the private key into the GitHub repository.</p><h2>4. Add the public key to GitHub</h2><p>Display the public key:</p><pre><code class="language-bash">cat ~/.ssh/id_ed25519.pub
</code></pre><p>Copy the entire line and add it to the SSH keys section of your GitHub account.</p><p>The public key can safely be registered with GitHub.</p><p>The private key must remain on the backup machine.</p><h2>5. Test SSH authentication</h2><p>Run:</p><pre><code class="language-bash">ssh -T git@github.com
</code></pre><p>A successful authentication produces a message similar to:</p><pre><code class="language-text">Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
</code></pre><p>This is expected.</p><p>GitHub does not provide an interactive shell through this SSH endpoint. The message confirms that authentication itself succeeded.</p><h2>6. Test the API token</h2><p>The backup script performs the API authentication automatically.</p><p>You can manually test the token with:</p><pre><code class="language-bash">curl -fsSL \
  -H "Authorization: Bearer $(cat ~/.config/github/token)" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/user
</code></pre><p>A successful response contains the authenticated GitHub account information.</p><p>Do not paste the response containing private account information into public issue trackers.</p><h2>7. Why are both required?</h2><p>The API and Git transport solve different problems.</p><h3>API</h3><p>The API answers:</p><blockquote><p>"Which repositories can this account access?"</p></blockquote><p>The script uses it to discover repositories, including private repositories and repositories accessible through organizations or collaboration.</p><h3>SSH</h3><p>SSH answers:</p><blockquote><p>"How do I download the actual Git repository?"</p></blockquote><p>The script uses each repository's SSH URL:</p><pre><code class="language-text">git@github.com:owner/repository.git
</code></pre><p>This means the Personal Access Token is not used as a Git password.</p><h2>8. Token security</h2><p>The token is deliberately not passed as a command-line argument.</p><p>Instead, the script supplies the authorization header to <code inline="">curl</code> through standard input.</p><p>This avoids exposing the token in the process command line.</p><p>The token is also not written into Git remote URLs.</p><p>For example, the script does <strong>not</strong> create remotes like:</p><pre><code class="language-text">https://TOKEN@github.com/owner/repository.git
</code></pre><p>Instead, the remote remains an SSH URL:</p><pre><code class="language-text">git@github.com:owner/repository.git
</code></pre><h2>9. Recommended permissions</h2><p>The token file should only be readable by its owner:</p><pre><code class="language-bash">chmod 600 ~/.config/github/token
</code></pre><p>The SSH private key should have similarly restrictive permissions:</p><pre><code class="language-bash">chmod 600 ~/.ssh/id_ed25519
</code></pre><p>The public key can remain readable:</p><pre><code class="language-bash">chmod 644 ~/.ssh/id_ed25519.pub
</code></pre><h2>10. Authentication troubleshooting</h2><h3>SSH authentication fails</h3><p>Run:</p><pre><code class="language-bash">ssh -vT git@github.com
</code></pre><p>Check that:</p><ul><li><p>the correct private key exists</p></li><li><p>the corresponding public key is registered with GitHub</p></li><li><p>the SSH agent is available if the key requires one</p></li><li><p>network access to GitHub SSH is available</p></li></ul><h3>API authentication fails</h3><p>Check that the token file exists:</p><pre><code class="language-bash">ls -l ~/.config/github/token
</code></pre><p>Check that it contains exactly one token:</p><pre><code class="language-bash">wc -l ~/.config/github/token
</code></pre><p>Then test the API request again.</p><h3>SSH account and API account do not match</h3><p>The script checks both identities.</p><p>For example:</p><pre><code class="language-text">API account    csiber
SSH account    another-user
</code></pre><p>This is reported as a mismatch.</p><p>This matters because the API may discover repositories belonging to one account while the SSH key belongs to another account with different repository permissions.</p><h2>Authentication model</h2><p>The complete authentication flow is therefore:</p><pre><code class="language-text">             GitHub
                │
       ┌────────┴─────────┐
       │                  │
   REST API              SSH
       │                  │
   PAT token           SSH key
       │                  │
       ▼                  ▼
 Repository          Git repository
 discovery            transfer
       │                  │
       └────────┬─────────┘
                ▼
          Local mirror
</code></pre><p>Keeping these two authentication paths separate makes the backup process easier to understand and avoids putting long-lived API credentials into Git configuration.</p></body></html><!--EndFragment-->
</body>
</html>
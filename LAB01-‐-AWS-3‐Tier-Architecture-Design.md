<html>
<body>
<!--StartFragment--><html contenteditable="false"><head><style>
a {
    text-decoration: none;
    color: #464feb;
}
tr th, tr td {
    border: 1px solid #e6e6e6;
}
tr th {
    background-color: #f5f5f5;
}
</style></head><tbody contenteditable="false"><tr><td style="vertical-align:top"><div style="font-family:'Segoe UI';font-size:14px;font-style:normal;font-weight:400;line-height:20px"><h1>✅ 🏗️ AWS 3-Tier Architecture Design (Advanced Lab)</h1>
<h2>🔷 ✅ High-Level Components</h2>
<h3>1. <strong>Public Tier (Internet Facing)</strong></h3>
<ul>
<li>Route53 (DNS)</li>
<li>CloudFront (optional but recommended)</li>
<li>Application Load Balancer (ALB)</li>
<li>Bastion Host (public subnet)</li>
</ul>
<hr>
<h3>2. <strong>Application Tier (Private)</strong></h3>
<ul>
<li>EC2 instances (WordPress)</li>
<li>Auto Scaling Group (ASG)</li>
<li>Launch Template</li>
<li>IAM Role (for SSM + CloudWatch)</li>
</ul>
<hr>
<h3>3. <strong>Data Tier</strong></h3>
<ul>
<li>Amazon RDS (MySQL / MariaDB)</li>
<li>Multi-AZ (recommended)</li>
<li>Private Subnet</li>
</ul>
<hr>
<h3>4. <strong>Management &amp; Security Layer</strong></h3>
<ul>
<li>Systems Manager (SSM – replace SSH if needed)</li>
<li>Secrets Manager / Parameter Store (instead of Key Vault in AWS)</li>
<li>CloudWatch + SNS</li>
<li>Lambda (auto-healing)</li>
<li>VPC Flow Logs</li>
</ul>
<hr>
<h1>✅ 🌐 Network Design (Production-like)</h1>
<h2>VPC (10.0.0.0/16)</h2>
<h3>Subnets:</h3>





























<div class="___i31lg00 f10pi13n f14t3ns0 f1nbblvp fat0sn4 f1ov4xf1 fekwl8i f1lmfglv f1oz7aqm f1abmfm4 f1w619qj f16h0jq8">
Tier | Subnet Type | AZ1 | AZ2
-- | -- | -- | --
Public | ALB + Bastion | 10.0.1.0/24 | 10.0.2.0/24
Private-App | WordPress EC2 | 10.0.3.0/24 | 10.0.4.0/24
Private-DB | RDS | 10.0.5.0/24 | 10.0.6.0/24

</div>
<hr>
<h3>Routing:</h3>
<ul>
<li>Public → Internet Gateway</li>
<li>Private → NAT Gateway (for outbound updates)</li>
<li>DB → no internet access</li>
</ul>
<hr>
<h1>✅ 🚀 Your Required Services (Mapped + Improved)</h1>
<h2>✅ 1. WordPress + RDS</h2>
<ul>
<li>WordPress runs on EC2 in private subnet</li>
<li>RDS (MySQL) in DB subnet group</li>
<li>DB access only from app SG</li>
</ul>
<hr>
<h2>✅ 2. Application Load Balancer</h2>
<ul>
<li>Internet-facing ALB</li>
<li>Listener → HTTP → Forward to Target Group (WordPress EC2)</li>
<li>Health check:</li>
</ul>
<pre node="[object Object]"><code>/wp-login.php
</code></pre>
<hr>
<h2>✅ 3. Bastion Host + Password Storage</h2>
<ul>
<li>Bastion in public subnet</li>
<li>Access via:
<ul>
<li>SSH (key pair) OR</li>
<li><strong>Better: AWS SSM Session Manager ✅ (no SSH exposure)</strong></li>
</ul>
</li>
</ul>
<h3>Secret Storage (AWS equivalent to Key Vault)</h3>
<ul>
<li>AWS Secrets Manager OR Parameter Store:</li>
</ul>
<pre node="[object Object]"><code>/prod/bastion/password
</code></pre>
<hr>
<h2>✅ 4. CloudWatch Monitoring</h2>
<p>Enable:</p>
<ul>
<li>EC2 metrics</li>
<li>RDS metrics</li>
<li>ALB metrics</li>
</ul>
<p>Add:</p>
<ul>
<li>CloudWatch Agent → CPU, memory, disk</li>
<li>Log groups:</li>
</ul>
<pre node="[object Object]"><code>/var/log/messages
/var/log/nginx
/var/log/httpd
</code></pre>
<hr>
<h2>✅ 5. Lambda for Auto-Healing ✅ (CORE SRE FEATURE)</h2>
<h3>Trigger:</h3>
<ul>
<li>CloudWatch Alarm → EC2 status check failed</li>
</ul>
<h3>Lambda Actions:</h3>
<p>✔ Restart EC2 instance<br>
✔ Re-register target to ALB<br>
✔ Scale ASG<br>
✔ Clear disk (advanced)</p></div></td></tr><tr></tr></tbody></html><!--EndFragment-->
</body>
</html>
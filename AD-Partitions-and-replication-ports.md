<html>
<body>
<!--StartFragment--><html><head></head><body><p>In Microsoft Active Directory (AD), the <strong>Directory Information Tree (DIT)</strong> is logically segmented into <strong>partitions</strong> (also called <em>naming contexts</em>) to optimize replication, manageability, and data segregation. Below is a comprehensive overview of the <strong>major AD partitions</strong>, their <strong>uses</strong>, <strong>replication behaviors</strong>, and the <strong>network ports and protocols</strong> involved in Active Directory operations.</p>
<hr>
<h2>🔹 Major Active Directory Partitions</h2>
<h3>1. <strong>Schema Partition</strong></h3>
<ul>
<li>
<p><strong>Purpose:</strong> Defines all object classes and attributes that can exist in the directory.</p>
</li>
<li>
<p><strong>Scope:</strong> Forest-wide.</p>
</li>
<li>
<p><strong>Replication:</strong> Replicated to all <strong>Domain Controllers (DCs)</strong> in the <strong>forest</strong>.</p>
</li>
<li>
<p><strong>Usage:</strong> Enables consistency in object structure across domains. For example, the definition of a "User" or "Computer" object is stored here.</p>
</li>
</ul>
<hr>
<h3>2. <strong>Configuration Partition</strong></h3>
<ul>
<li>
<p><strong>Purpose:</strong> Stores configuration data for the forest and services (e.g., sites, services, partitions, forest-wide settings).</p>
</li>
<li>
<p><strong>Scope:</strong> Forest-wide.</p>
</li>
<li>
<p><strong>Replication:</strong> Replicated to all DCs in the <strong>forest</strong>.</p>
</li>
<li>
<p><strong>Usage:</strong> Defines the topology for replication, naming contexts, and global settings like service connection points.</p>
</li>
</ul>
<hr>
<h3>3. <strong>Domain Partition</strong></h3>
<ul>
<li>
<p><strong>Purpose:</strong> Contains all objects specific to a given domain (users, groups, computers, organizational units).</p>
</li>
<li>
<p><strong>Scope:</strong> Domain-specific.</p>
</li>
<li>
<p><strong>Replication:</strong> Replicated <strong>only</strong> to all DCs <strong>within the same domain</strong>.</p>
</li>
<li>
<p><strong>Usage:</strong> This is the primary partition for domain operations like authentication, group policy, and user/group management.</p>
</li>
</ul>
<hr>
<h3>4. <strong>Application Partition</strong> <em>(Optional/Custom)</em></h3>
<ul>
<li>
<p><strong>Purpose:</strong> Stores application-specific data that needs to be widely available but not domain-specific (e.g., DNS zone data).</p>
</li>
<li>
<p><strong>Scope:</strong> Can be replicated to specific DCs in the forest.</p>
</li>
<li>
<p><strong>Replication:</strong> Controlled manually or by application (e.g., DNS application partition replicates only to DNS servers).</p>
</li>
<li>
<p><strong>Usage:</strong> Used by applications like <strong>AD-integrated DNS</strong>, which require custom replication scope and separation from domain data.</p>
</li>
</ul>
<hr>
<h2>🔹 Replication Topology and Behavior</h2>
<h3>🧠 AD Replication Model</h3>
<ul>
<li>
<p><strong>Multimaster Replication:</strong> All DCs hold a writable copy (except RODCs), and changes can be made on any DC.</p>
</li>
<li>
<p><strong>Conflict Resolution:</strong> Based on a combination of USNs (Update Sequence Numbers), version numbers, timestamps, and originating DC GUIDs.</p>
</li>
</ul>
<h3>🔁 Intra-Site Replication</h3>
<ul>
<li>
<p><strong>Topology:</strong> Automatically generated and optimized by the <strong>Knowledge Consistency Checker (KCC)</strong>.</p>
</li>
<li>
<p><strong>Protocol:</strong> Uses <strong>RPC over IP</strong> for efficient replication within a single AD site.</p>
</li>
<li>
<p><strong>Schedule:</strong> Frequent, change-notification triggered with a default latency of <strong>15 seconds</strong> and a maximum delay of <strong>3 seconds</strong> after notification.</p>
</li>
</ul>
<h3>🌐 Inter-Site Replication</h3>
<ul>
<li>
<p><strong>Topology:</strong> Manually configured <strong>site links</strong> determine the replication path.</p>
</li>
<li>
<p><strong>Protocol:</strong> Can use either:</p>
<ul>
<li>
<p><strong>RPC over IP</strong> (default, secure, for AD data and SYSVOL)</p>
</li>
<li>
<p><strong>SMTP</strong> (only for schema and configuration partitions; not for domain partition)</p>
</li>
</ul>
</li>
<li>
<p><strong>Schedule:</strong> Less frequent, <strong>scheduled</strong> replication (default: every 180 minutes).</p>
</li>
<li>
<p><strong>Compression:</strong> Enabled by default to reduce bandwidth over WAN.</p>
</li>
</ul>
<hr>
<h2>🔹 Network Ports and Protocols Used in Active Directory</h2>
<h3>✳️ Core AD Communication Ports</h3>

Service | Port/Protocol | Direction | Purpose
-- | -- | -- | --
LDAP | TCP/389 | Bidirectional | Directory access (standard)
LDAP over SSL (LDAPS) | TCP/636 | Bidirectional | Secure LDAP access
Global Catalog | TCP/3268 | Bidirectional | GC queries (partial domain replica)
Global Catalog over SSL | TCP/3269 | Bidirectional | Secure GC queries
Kerberos | TCP/88, UDP/88 | Bidirectional | Authentication
DNS | TCP/53, UDP/53 | Bidirectional | Name resolution, AD-integrated DNS
SMB (for SYSVOL, Netlogon, etc.) | TCP/445 | Bidirectional | File replication, GPO, login scripts
RPC Endpoint Mapper | TCP/135 | Bidirectional | Service location (especially for AD RPC communication)
RPC Dynamic Ports | TCP/49152–65535 (default) | Bidirectional | Dynamic assignment for RPC-based services, including replication


<hr>
<h2>🔹 Additional Considerations</h2>
<ul>
<li>
<p><strong>Read-Only Domain Controllers (RODCs):</strong> Store a read-only copy of domain partition only. Schema and configuration partitions are read-only by design on RODCs. They never hold FSMO roles.</p>
</li>
<li>
<p><strong>FSMO Role Ownership:</strong> Schema and Domain Naming Masters operate at the forest level; others operate at the domain level and are linked to these partitions.</p>
</li>
</ul>
</body>
</html>
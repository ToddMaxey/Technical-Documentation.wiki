<html>
<body>
<!--StartFragment--><html><head></head><body><p>This response is divided into two major parts:</p>
<hr>
<h2>🧩 PART 1: <strong>Registry Settings to Control the Ephemeral Port Range</strong></h2>
<p>Ephemeral (dynamic) ports are assigned by the operating system when a network service does not request a specific port. Windows allows for controlling the <strong>start and end range</strong> of ephemeral ports for both <strong>TCP</strong> and <strong>UDP</strong> via registry settings.</p>
<h3>✅ Applicable Registry Keys</h3>
<p><strong>For Windows Server 2008 and later</strong> (including Windows 10/11, Server 2016/2019/2022):</p>

Setting | Registry Path | Value Name | Type | Description
-- | -- | -- | -- | --
Start Port | HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters | MaxUserPort | REG_DWORD | Highest port in the ephemeral range (default: 65535)
Number of Ports | HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters | MaxUserPort | REG_DWORD | Number of ports used in the dynamic range
Start Port | HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters | StartPort | REG_DWORD | (Less common; may require ReservedPorts setup)


<hr>
<h2>🧭 Final Notes</h2>
<ul>
<li>
<p>When <strong>constraining dynamic port ranges</strong> or <strong>assigning fixed ports</strong>, ensure:</p>
<ul>
<li>
<p><strong>Firewall exceptions</strong> are created.</p>
</li>
<li>
<p><strong>Conflicts</strong> are avoided with reserved or ephemeral port ranges.</p>
</li>
<li>
<p><strong>Group Policy</strong>, if applicable, is checked for overriding values.</p>
</li>
</ul>
</li>
<li>
<p>For <strong>high-security environments</strong>, fixed port mapping via registry is critical to minimize firewall aperture and lateral threat exposure.</p>
</li>
</ul>
<hr>
</body></html><!--EndFragment-->
</body>
</html>
<h3>Step 1: Create Network</h3>
--
  | <p>Network? Yes, the network in here is our own local network. So, your instances will be not mixed up with the others. You can imagine this as your own LAN (Local Area Network) in the cloud.</p>
  | <ol>
  | <li>Go to <strong>Network &gt; Networks</strong> and then click <strong>Create Network</strong>.</li>
  | <li>In <strong>Network</strong> tab, fill <strong>Network Name</strong> for example <code>internal</code> and then click <strong>Next</strong>.</li>
  | <li>In <strong>Subnet</strong> tab,
  | <ol>
  | <li>Fill <strong>Network Address</strong> with appropriate CIDR, for example <code>192.168.1.0/24</code>. Use <a href="https://en.wikipedia.org/wiki/Private_network" target="_blank">private network CIDR block</a> as the best practice.</li>
  | <li>Select <strong>IP Version</strong> with appropriate IP version, in this case <code>IPv4</code>.</li>
  | <li>Click <strong>Next</strong>.</li>
  | </ol>
  | </li>
  | <li>In <strong>Subnet Details</strong> tab, fill <strong>DNS Name Servers</strong> with 8.8.8.8 (Google DNS) and then click <strong>Create</strong>.</li>
  | </ol>
  | <h3>Step 2: Create Instance</h3>
  | <p>Now, we will create an instance. The instance is a virtual machine in the cloud, like AWS EC2. You need the instance to connect to the network that we just created in the previous step.</p>
  | <ol>
  | <li>Go to <strong>Compute &gt; Instances</strong> and then click <strong>Launch Instance</strong>.</li>
  | <li>In <strong>Details</strong> tab,
  | <ol>
  | <li>Fill <strong>Instance Name</strong>, for example <code>Ubuntu 1.</code></li>
  | <li>Select <strong>Flavor</strong>, for example <code>m1.medium</code>.</li>
  | <li>Fill <strong>Instance Count</strong> with <strong>1</strong>.</li>
  | <li>Select <strong>Instance Boot Source</strong> with <strong>Boot from Image</strong>.</li>
  | <li>Select <strong>Image Name</strong> with <strong>Ubuntu 14.04 amd64 (243.7 MB)</strong> if you want install Ubuntu 14.04 in your virtual machine.</li>
  | </ol>
  | </li>
  | <li>In <strong>Access &amp; Security</strong> tab,
  | <ol>
  | <li>Click [<strong>+</strong>] button of <strong>Key Pair</strong> to import key pair. This key pair is a public and private key that we will use to connect to the instance from our machine.</li>
  | <li>In <strong>Import Key Pair</strong> dialog,
  | <ol>
  | <li>Fill <strong>Key Pair Name</strong> with your machine name (for example Edward-Key).</li>
  | <li>Fill <strong>Public Key</strong> with your <strong>SSH public key</strong> (usually is in ~/.ssh/id_rsa.pub). See description in Import Key Pair dialog box for more information. If you are using Windows, you can use <strong>Puttygen</strong> to generate key pair.</li>
  | <li>Click <strong>Import key pair</strong>.</li>
  | </ol>
  | </li>
  | <li>In <strong>Security Groups</strong>, mark/check <strong>default</strong>.</li>
  | </ol>
  | </li>
  | <li>In <strong>Networking</strong> tab,
  | <ol>
  | <li>In <strong>Selected Networks</strong>, select network that have been created in Step 1, for example <code>internal</code>.</li>
  | </ol>
  | </li>
  | <li>Click <strong>Launch</strong>.</li>
  | <li>If you want to create multiple instances, you can repeat step 1-5. I created one more instance with instance name <code>Ubuntu 2</code>.</li>
  | </ol>
  | <h3>Step 3: Create Router</h3>
  | <p>I guess you already know what router is. In the step 1, we created our network, but it is isolated. It doesn&#8217;t connect to the internet. To make our network has an internet connection, we need a router that running as the gateway to the internet.</p>
  | <ol>
  | <li>Go to <strong>Network &gt; Routers</strong> and then click <strong>Create Router</strong>.</li>
  | <li>Fill <strong>Router Name </strong>for example <code>router1</code> and then click <strong>Create router</strong>.</li>
  | <li>Click on your <strong>router name link</strong>, for example <code>router1</code>, <strong>Router Details</strong> page.</li>
  | <li>Click <strong>Set Gateway</strong> button in upper right:
  | <ol>
  | <li>Select <strong>External networks</strong> with <strong>external</strong>.</li>
  | <li>Then <strong>OK</strong>.</li>
  | </ol>
  | </li>
  | <li>Click <strong>Add Interface</strong> button.
  | <ol>
  | <li>Select <strong>Subnet </strong>with the network that you have been created in Step 1.</li>
  | <li>Click <strong>Add interface</strong>.</li>
  | </ol>
  | </li>
  | <li>Go to <strong>Network &gt; Network Topology</strong>. You will see the network topology. In the example, there are two network, i.e. external and internal, those are bridged by a router. There are instances those are joined to internal network.</li>
  | </ol>
  | <h3>Step 4: Configure Floating IP Address</h3>
  | <p><em>Floating IP address</em> is public IP address. It makes your instance is accessible from the internet. When you launch your instance, the instance will have a private network IP, but no public IP. In OpenStack, the public IPs is collected in a pool and managed by admin (in our case is TryStack). You need to request a public (floating) IP address to be assigned to your instance.</p>
  | <ol>
  | <li>Go to <strong>Compute &gt; Instance</strong>.</li>
  | <li>In one of your instances, click <strong>More &gt; Associate Floating IP</strong>.</li>
  | <li>In <strong>IP Address</strong>, click Plus [<strong>+</strong>].</li>
  | <li>Select <strong>Pool</strong> to <strong>external</strong> and then click <strong>Allocate IP</strong>.</li>
  | <li>Click <strong>Associate</strong>.</li>
  | <li>Now you will get a public IP, e.g. 8.21.28.120, for your instance.</li>
  | </ol>
  | <h3>Step 5: Configure Access &amp; Security</h3>
  | <p>OpenStack has a feature like a firewall. It can whitelist/blacklist your in/out connection. It is called <em>Security Group</em>.</p>
  | <ol>
  | <li>Go to <strong>Compute &gt; Access &amp; Security</strong> and then open <strong>Security Groups</strong> tab.</li>
  | <li>In <strong>default</strong> row, click <strong>Manage Rules</strong>.</li>
  | <li>Click <strong>Add Rule</strong>, choose <strong>ALL ICMP</strong> rule to enable ping into your instance, and then click <strong>Add</strong>.</li>
  | <li>Click <strong>Add Rule</strong>, choose <strong>HTTP</strong> rule to open HTTP port (port 80), and then click <strong>Add</strong>.</li>
  | <li>Click <strong>Add Rule</strong>, choose <strong>SSH </strong>rule to open SSH port (port 22), and then click <strong>Add</strong>.</li>
  | <li>You can open other ports by creating new rules.</li>
  | </ol>
  | <h3>Step 6: SSH to Your Instance</h3>
  | <p>Now, you can SSH your instances to the floating IP address that you got in the step 4. If you are using Ubuntu image, the SSH user will be ubuntu.</p>

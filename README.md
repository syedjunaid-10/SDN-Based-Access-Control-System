# SDN-Based-Access-Control-System
SRN: PES2UG24AM166  Overview SDN-based security using Ryu &amp; Mininet. Decouples Control/Data planes via OpenFlow 1.3.  Logic Allow: h1 &lt;-> h2 (Whitelisted)  Block: h3 (Unauthorized MAC)  Execution Start Controller: ryu-manager controller.py  Start Mininet: sudo mn --topo single,3 --mac --controller remote  Test: h3 ping h1 (Drops

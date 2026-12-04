# FrameGuard — MACsec educational lab
Open `index.html` in a modern browser. If Web Crypto is unavailable from a file URL, serve it over localhost or HTTPS (GitHub Pages). No dependencies, accounts, network traffic or credentials. English/Arabic toggle. Three synthetic scenarios compare actual CRC-32 of sample bytes with actual AES-GCM authentication and a simplified strict sequence check. This is not a full implementation of IEEE 802.1AE; key agreement, complete Ethernet framing and configurable replay windows are outside scope.

References: IEEE 802.1AE-2018 https://standards.ieee.org/ieee/802.1AE/7154/ ; IEEE 802.1 MACsec https://1.ieee802.org/security/802-1ae/ ; Cisco MACsec https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/macsec/configuration/xe-3s/macsec-xe-3s-book.html . AI assistance: OpenAI ChatGPT (GPT-6.2), implementation and drafting.

Live lab: https://nice-ddos.github.io/portguard-8021x/

Previous PortGuard (802.1X) lab: https://nice-ddos.github.io/portguard-8021x/portguard/

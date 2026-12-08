# Bypass protection Cloudfront, Akamai, Incapsula

Sometimes your production environment is protected with an extra security system like a CDN or a Firewall.

To send screenshot requests from a predictable IP address, open **Edit project settings > Advanced > Optimization > IP address**, select **Use our single IP address**, and click **Save changes**. Diffy then uses `138.201.56.149` for IPv4 and `2a01:4f8:172:1189::2` for IPv6.

Choose the guide for your protection service.

* [Akamai](bypass-akamai-protection.md)
* [Cloudflare](bypass-cloudflare-protection.md)
* [Imperva Incapsula](bypass-imperva-incapsula-protection.md)

<figure><img src="../../.gitbook/assets/diffy-project-settings-single-ip-address.png" alt=""><figcaption><p>Project settings single IP address</p></figcaption></figure>

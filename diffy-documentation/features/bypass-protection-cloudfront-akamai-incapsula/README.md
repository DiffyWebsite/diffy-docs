# Bypass protection Cloudfront, Akamai, Incapsula

Sometimes your production environment is protected with an extra security system like a CDN or a Firewall.

To send screenshot requests from a predictable IP address, open **Edit project settings > Advanced > Optimization > IP address**, select **Use our single IP address**, and click **Save changes**. Diffy then uses `138.201.56.149` for IPv4 and `2a01:4f8:172:1189::2` for IPv6.

Choose the guide for your protection service.

* [Akamai](bypass-akamai-protection.md)
* [Cloudflare](#cloudflare)
* [Imperva Incapsula](bypass-imperva-incapsula-protection.md)

<figure><img src="../../.gitbook/assets/diffy-project-settings-single-ip-address.png" alt=""><figcaption><p>Project settings single IP address</p></figcaption></figure>

## Cloudflare

If a Diffy screenshot shows a Cloudflare challenge or block page, open **Security Events** for the affected site in Cloudflare. Find the request by its time and Diffy source IP, then check which security feature acted on it.

1. In **Security rules**, select **Create rule > Custom rules** and name the rule `Allow Diffy screenshots`.
2. In the expression editor, enter `ip.src in {138.201.56.149 2a01:4f8:172:1189::2}`.
3. Choose **Skip** and select only the feature identified in Security Events. For example, if Super Bot Fight Mode issued the challenge, select **All Super Bot Fight Mode rules**. Basic Bot Fight Mode does not support skip rules.
4. Place the rule before any custom rule it needs to skip and deploy it. In Diffy, click **Take test screenshot** and confirm the screenshot shows your page.

For details on which protections you can skip or how an IP Access rule handles allowed addresses, see Cloudflare’s [skip rule guide](https://developers.cloudflare.com/waf/custom-rules/skip/) and [IP Access rules documentation](https://developers.cloudflare.com/waf/tools/ip-access-rules/).


### DNS setup on Namecheep

A domain validation problem was caused by the TXT record provided by Github which did not work “as is” in the Namecheap host field.  

`.mlayer.org` must be trimmed from the end of the `_github-pages-challenge-<username>.mlayer.org` value.  

This is because Namecheap automatically appends `.mlayer.org` to any host field.  So, our Namecheap actual value was `_github-pages-challenge-<username>.mlayer.org.mlayer.org`.  

This behaviour can vary by DNS provider.
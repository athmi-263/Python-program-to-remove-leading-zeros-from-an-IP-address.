# Python-program-to-remove-leading-zeros-from-an-IP-address.

.CODING

import re
ip = "216.08.094.196"
string = re.sub(r'\.0+', '.', ip)

print(string)

Output
216.8.94.196

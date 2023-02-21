## _Features_

- All available fields according to [RFC9116](https://www.rfc-editor.org/rfc/rfc9116) can be configured
  - except for **Canonical** which is generated automatically based on visited URL
  - and **Expires** which is generated automatically based on time of visit + 1 year
- Only configured fields will be shown in the output
- Output will be signed if a valid OpenPGP key is supplied
- If a website has a local security.txt file present then the script will not run, so your customers can still create their own security.txt file
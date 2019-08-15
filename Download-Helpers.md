# IEEE
**Note:** this might be good to implement as a `pubs` plugin. But for what it's worth, it works.

Requirements:

- zsh
- jq
- sed
- perl
- curl/wget

Put this script for example into a script folder in your pubs folder, `~/.pubs/.scripts/ieeeimport.sh`:

```zsh
#!/usr/bin/zsh

if [[ $1 = "doi" ]];
then
	doi=$2
	url="https://doi.org/$doi"
	location=$(curl --silent -I $url 2>&1 | perl -n -e '/^location: (.*)$/ && print "$1\n"')
	arnumber=$(echo $location | sed 's/\//\n/g' | tail -n 2 | head -n 1)
elif [[ $1 = "link" ]];
then
	url="$2"
	a=("${(s|/|)url}")
	arnumber=$a[4]
	wget $url --quiet -O index.html
	doi=$(grep -oP '(?<=global.document.metadata=).*' index.html | sed 's/.$//' | jq '.doi' | sed 's/\"//g')
	rm index.html
fi

echo "DOI:\t$doi"
echo "ARN:\t$arnumber"
url="http://ieeexplore.ieee.org/stampPDF/getPDF.jsp?tp=&isnumber=&arnumber=$arnumber"
wget $url --quiet -O $arnumber.pdf

pubs add -D $doi -d $arnumber.pdf --move
```

The script can then be given an IEEE link to a paper, or its DOI to add it with the pdf to `pubs`:

```bash
$ ~/.pubs/.scripts/ieeeimport.sh link https://ieeexplore.ieee.org/document/6515173
DOI:	10.1109/ACCESS.2013.2260813
ARN:	6515173
added to pubs:
[Rappaport_2013] Rappaport, T. S. et al. "Millimeter Wave Mobile Communications for 5G Cellular: It Will Work!" IEEE Access (2013)
6515173.pdf was moved to the pubs repository.
```

or

```bash
$ ~/.pubs/.scripts/ieeeimport.sh doi 10.1109/ACCESS.2013.2260813
DOI:	10.1109/ACCESS.2013.2260813
ARN:	6515173
added to pubs:
[Rappaport_2013] Rappaport, T. S. et al. "Millimeter Wave Mobile Communications for 5G Cellular: It Will Work!" IEEE Access (2013)
6515173.pdf was moved to the pubs repository.
```

Add aliases to `pubsrc`:

```ini
[[alias]]
...
ieee = ~/.pubs/.scripts/ieeeimport.sh doi $1
ieeelink = ~/.pubs/.scripts/ieeeimport.sh link $1
```

Usage:

```bash
$ pubs ieee 10.1109/ACCESS.2013.2260813
...
```

Alternatively, by using `xclip`/`xargs` (on linux) you can visually select the DOI or the link and use these aliases:

```ini
[[alias]]
...
ieee = !xclip -o | xargs ~/.pubs/.scripts/ieeeimport.sh doi
ieeelink = !xclip -o | xargs ~/.pubs/.scripts/ieeeimport.sh link
```

Usage:

```bash
$ pubs ieee
...
```
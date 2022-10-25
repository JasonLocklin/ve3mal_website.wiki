## Watch JT-Modes decodes for a list of friends, and push notifications to mobile or computer

Create a text file titled "frenz" in the same directory as this line is run, with one callsign per line.

This uses ntfy.sh for push notifications -you will need to create a "topic" on there and update 
"INSERT_YOUR_TOPIC_HERE" below to your topic name.


`tail -f ~/.local/share/WSJT-X/ALL.TXT -f ~/.local/share/JS8Call/ALL.TXT | grep -f frenz --line-buffered | awk 'NR==FNR{pat[];next}{for(term in pat){if(~term){system("curl -d "  "_heard_on_"   " ntfy.sh/INSERT_YOUR_TOPIC_HERE") }}}' frenz -`


Explanation:
* tail -f ... -Watches the ALL.TXT files for new decodes, check that that location is correct for your settup
* grep -f frenz --line-buffered  -This filters to only use lines containing your "Friends" and sends the results, line by line, to awk
* awk ... -This checks that the "Friend" is actually in the decode column (not someone calling your friend), reformats the line to something very short, and uses curl to post the text to ntfy.sh.

ntfy is free and works very well on both on phones and computers.

This can also be done with hamalert, by setting a list of watched callsigns and ensuring that you are the "spotter call" but pskreporter often filters or delays things when busy, so it's not as reliable.


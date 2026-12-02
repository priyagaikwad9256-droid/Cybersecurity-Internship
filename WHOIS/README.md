
# WHOIS Reconnaissance Practicals

## Objective
To learn how to collect and analyze publicly available domain registration information using the WHOIS tool.

## Tool Used
- WHOIS
- Ubuntu on WSL2

## Target Domain
amazon.com

## Practicals Covered

1. WHOIS information gathering
2. Checking domain status
3. Finding registrar information
4. Checking domain creation date
5. Checking domain expiry date
6. Finding name servers
7. Saving WHOIS output into a text file
8. Reading WHOIS records using cat
9. Searching information using grep
10. Filtering multiple fields using grep -E
11. Extracting registrant organization details
12. Finding country, city and state information
13. Extracting postal code information
14. Finding contact email and phone information
15. Saving contact details into a separate file
16. Checking file permissions and size
17. Counting lines, words and bytes using wc
18. Displaying selected lines using head and tail
19. Sorting records using sort
20. Removing duplicate lines using uniq
21. Comparing files using diff and cmp
22. Creating and checking backup files

## Important Commands

```bash
whois amazon.com
whois amazon.com > amazon_whois.txt
cat amazon_whois.txt
grep -i "Registrar:" amazon_whois.txt
grep -i "Name Server:" amazon_whois.txt
grep -i "Creation Date" amazon_whois.txt
grep -i "Expiry Date" amazon_whois.txt
grep -i "Email:" amazon_whois.txt
grep -i "Phone:" amazon_whois.txt
wc -l amazon_contact.txt
wc -w amazon_contact.txt
wc -c amazon_contact.txt
head -n 5 amazon_contact.txt
tail -n 3 amazon_contact.txt
sort amazon_contact.txt
sort amazon_contact.txt | uniq
```

## Files Created

- amazon_whois.txt
- amazon_summary.txt
- amazon_clean.txt
- amazon_final_backup.txt
- amazon_contact.txt

## Learning Outcome

Learned how to gather domain registration information, extract important WHOIS fields, filter records, manage text files, and analyze domain information using Linux commands.

## Safety Note

This practical was performed for educational purposes using publicly available WHOIS information.

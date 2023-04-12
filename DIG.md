# dig google.com
```
; <<>> DiG 9.10.6 <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 64960
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4000
;; QUESTION SECTION:
;google.com.			IN	A

;; ANSWER SECTION:
google.com.		264	IN	A	142.251.40.142

;; Query time: 45 msec
;; SERVER: 10.0.1.45#53(10.2.201.45)
;; WHEN: Wed Apr 12 15:16:44 EDT 2023
;; MSG SIZE  rcvd: 55
```
# dig -x 142.251.40.142
```
; <<>> DiG 9.10.6 <<>> -x 142.251.40.142
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 54458
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4000
;; QUESTION SECTION:
;142.40.251.142.in-addr.arpa.	IN	PTR

;; ANSWER SECTION:
142.40.251.142.in-addr.arpa. 86400 IN	PTR	lga25s80-in-f14.1e100.net.

;; Query time: 49 msec
;; SERVER: 10.0.1.45#53(10.2.201.45)
;; WHEN: Wed Apr 12 15:20:10 EDT 2023
;; MSG SIZE  rcvd: 95
```
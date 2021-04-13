När du är klar med din user story ska den gren du arbetat med mergeas med main branch.

Guide:
1. Gör en commit och pusha mot din egna branch.
2. Gå sedan in på Git > Branch/Tag >  Switch to branch...
3. Byt branch till origion/main
4. Gör en fetch och pull av origin/main (för att säkerställa att du arbetar mot den senaste versionen).
5. Gå sedan in på Git > Branch > Merge revision
6. Välj din gren i fältet Revision, t.ex. origin/SearchBlogPost (välj alltid den branch som är från origin).
7. Välj Fast-forward if possible och tryck på Merge.

    Om inga konflikter:
8.a Bygg och testkör applikationen för att säkerställa att den fungerar.
8.b Push till origin/main.

    Om konflikter:
9.a Välj resolve för att lösa dessa.
9.b Bygg och testkör applikationen för att säkerställa att den fungerar.
9.c Gör en commit (beskriv gärna i kommentaren att det funnits konflikter) och Push till origin/main.

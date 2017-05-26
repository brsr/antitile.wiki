A triangular subdivision △(a,b)  and a quad subdivision □(c,d) are _compatible_ if:
* The same number of vertices lie along the base edge. This is equivalent to `gcd(a, b) - 1 = gcd(c, d) - 1`
* The same number of edges cross the base edge, excluding ones that meet a vertex at the edge. This is equivalent to 
`2a + 2b - 3gcd(a,b) = c + d - 2gcd(c, d)`. Since the above requires the `gcd` s to be equal, `c + d + g = 2(a + b)` where `g = gcd(a, b) = gcd(c, d)`. As a consequence, for there to be a compatible △ for □(c,d), `c + d + g` must be even.
* The same number of edges lie on the base edge. (only affects Class I. Under the usual definition of gcd, the above equation covers this.)
* Something about edges that cross the base edge not creating repeated edges

Therefore:
1. □(1,0) is compatible with △(1,0)
2. Iff □(a,b) is compatible with △(c,d), then □(na,nb) is compatible with △(nc,nd) for all positive integers n.
3. By 1 and 2, □(n,0) is compatible with △(n,0) (Class I)
4. Iff □(a,b) is compatible with △(c,d), then □(b,a) is compatible with △(d,c) (symmetry).
5. □(1,2) is compatible with △(1,1) (by inspection)
6. By 5 and 2, △(n,n) is compatible with □(n,2n) and □(2n,n) (Class II triangles)
7. □(1,1) has 2 vertices lying on the base edge, no edges crossing the base edge, and no edges lying on the base edge. There is no compatible △.
8. By 7 and 2, □(n,n) is not compatible with any △. (Class II squares)
9. If □(a_1,b_1) is compatible with △(c_1,d_1), and □(a_2,b_2) is compatible with △(c_2,d_2), it does not follow that the composed subdivision □(a_1,b_1)□(a_2,b_2) is compatible with △(c_1,d_1)△(c_2,d_2). △(1,1)△(1,1) = △(3,0); □(1,2)□(1,2) = □(4,3); □(1,2)□(2,1) = □(5,0)
10. □(2,3) is compatible with △(2,1), but □(2,3) is not compatible with △(1,2) due to repeated edges.
11. □(4,1) and □(1,4) are also compatible with △(2,1) (?)
12. □(5,2) is compatible with △(3,1)
13. □(2,7) is compatible with △(3,2)

Questions:
* Is there at most one △ compatible with each □? If so, is there a (partial) function from △(a, b) to □(c, d)?
* If not, can another criteria be added to make it so?

Some of this was determined by staring at [Category:Subdivision_triangles](https://commons.wikimedia.org/wiki/Category:Subdivision_triangles) and [Category:Subdivision_squares](https://commons.wikimedia.org/wiki/Category:Subdivision_squares) on Wikimedia Commons.

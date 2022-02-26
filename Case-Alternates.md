# Case Alternates

In older versions of Nial, if you wanted to have multiple labels in a case statement execute the same code, you would have to write something like this:

```
case a from
	x: bar 5; end
	y: foo 5; end
	z: foo 5; end
endcase;
```

Now, using the vertical bar (|) to show case alternates, you can write that like this:


```
case a from
	x:     bar 5; end
	y | z: foo 5; end
endcase
```
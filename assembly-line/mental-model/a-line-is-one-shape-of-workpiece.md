# A Line Is One Shape of Workpiece

A line works on one shape of workpiece. If the shape of the workpiece changes, it's a different
line.

The shape is what the workpiece is: the set of things it can be. "Any document a client
receives" is one shape. "A purchase invoice to book" is another, even when it's the same PDF.

"A line does one job" doesn't define a line. A job can be cut at any granularity, so it can't
tell you where one line ends and the next begins. The shape can.

A line that extracts data from every document and then books vendor invoices in Tally is doing
two top-level things at once. Its first half works on every document; its second half works only
on purchase invoices. The grain changes partway down the line. Sales invoices, purchase orders
and other documents would each need a workflow of their own, and the checks depend on what kind
of document it is. So reading documents is one line, ending once the data is written back to the
documents app. Each kind of document that needs more work is picked up from there by a line of
its own.

## Why

When every workpiece on a line is the same kind of thing, the line's purpose can be said in one
sentence and every station's job is clear. When the shape changes partway, half the line works on
everything and half on a subset, and the line stops making sense to the person who runs it.

## Related Notes

- [Review a Line Against the Method](/assembly-line/review-a-line-against-the-method.md)
- [Cutting work into lines](https://assemblyline.sh/docs/method/cut-lines)

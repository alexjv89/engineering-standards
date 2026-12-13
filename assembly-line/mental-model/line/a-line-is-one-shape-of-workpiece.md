# A Line Is One Shape of Workpiece

A line works on one shape of workpiece. When the shape of the workpiece changes, a different line
starts.

The shape is what the workpiece is: the set of things that it can be. "Any document that a client
receives" is one shape. "A purchase invoice to book" is a different shape, even when it is the
same PDF.

"A line does one job" does not define a line. You can cut a job at any size, so a job does not
show where one line ends and the next line starts. The shape shows it.

A line that extracts data from every document and then books purchase invoices in Tally does two
top-level jobs. Its first half works on every document. Its second half works only on purchase
invoices. So the shape changes partway down the line.

Sales invoices, purchase orders and other kinds of document each need a line of their own. Each
kind also needs its own checks. So one line reads every document, and it ends when it writes the
data back to the documents app. Then a line of its own takes each kind of document that needs
more work from the documents app.

## Why

When every workpiece on a line has the same shape, one sentence states the purpose of the line.
The job of each station is also clear. When the shape changes partway, half of the line works on
all workpieces and half works on some of them. Then the person who runs the line cannot
understand it.

## Related Notes

- [How a Line Fits Together](/assembly-line/mental-model/how-a-line-fits-together.md)
- [A Line Is Stated as Its Happy Path](/assembly-line/mental-model/line/a-line-is-stated-as-its-happy-path.md)
- [Simplified Technical English](/principles/documentation/voice/simplified-technical-english.md)
- [Review a Line Against the Method](/assembly-line/review-a-line-against-the-method.md)
- [Cutting work into lines](https://assemblyline.sh/docs/method/cut-lines)

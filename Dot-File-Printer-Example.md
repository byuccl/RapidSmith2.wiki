Below is an example of how to run the DotFilePrinter for a design.



`public static void main(String[] args) throws IOException {`
    `System.out.println("Loading Device and Design...");		`
    `// replace with your file location`
    `String checkpoint = "C:\\Users\\ecestudent\\Documents\\Research\\Tincr\\TestTCP\\count16.tcp";`
    `TincrCheckpoint tcp = VivadoInterface.loadTCP(checkpoint);`
    `CellDesign design = tcp.getDesign();`
		
    `System.out.println("Printing DOT file...");`
    `// testing dot string stuff	`
    `DotFilePrinter dotFilePrinter = new DotFilePrinter(design);`
    `// replace with your file location`
    `String fileout = "C:\\Users\\ecestudent\\Documents\\Research\\netlist.dot";`
    `dotFilePrinter.printPlacementDotFile(fileout);`
	
    `// dot gives the best results, but the GraphViz program used to render can be changed`
    `displayDotFile(fileout, "dot");`
`}`
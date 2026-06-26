# RelationsDigraphs
A Relations Digraph is a visual tool used to model binary relations in discrete mathematics. Elements of a set are drawn as vertices or nodes.

public class RelationsDigraphs {
    
	private static final char[] LABELS = {'A', 'B', 'C', 'D'};
	
	public static void main(String[] args) {
		int[][] matrix1 = buildMatrix1();
		int[][] matrix2 = buildMatrix2();
		
		displayMatrix(matrix1, "Matrix 1");
		System.out.println("Connections in Matrix 1: " + countConnections(matrix1));
		System.out.println();
		
		displayMatrix(matrix2, "Matrix 2");
		System.out.println("Connections in Matrix 2: " + countConnections(matrix2));
		System.out.println();
		
		computeAndDisplayProduct(matrix1, matrix2);
	}
	
	public static int[][] buildMatrix1() {
		return new int[][] {
			{1, 0, 0, 1},
			{0, 1, 0, 1},
			{0, 0, 1, 0},
			{1, 1, 1, 0}
		};
	}
	
	public static int[][] buildMatrix2() {
		return new int[][] {
			{0, 1, 1, 1},
			{1, 1, 0, 1},
			{0, 1, 0, 1},
			{1, 0, 1, 0}
		};
	}
	
	public static void computeAndDisplayProduct(int[][] m1, int[][] m2) {
		int rows = m1.length;
		int cols = m2[0].length;
		int[][] result = new int[rows][cols];
		
		for (int i = 0; i < rows; i++) {
			for (int j = 0; j < cols; j++) {
				int bitwiseOrSum = 0;
				for (int k = 0; k < m1[0].length; k++) {
					int product = m1[i][k] * m2[k][j];
					if (product == 1 || bitwiseOrSum == 1) {
						bitwiseOrSum = 1;
					}
				}
				result[i][j] = bitwiseOrSum;
			}
		}
		
		displayMatrix(result, "Boolean Product Matrix");
		System.out.println("Connections in Product Matrix: " + countConnections(result));
	}
	
	public static int countConnections(int[][] matrix) {
		int count = 0;
		for (int[] row : matrix) {
			for (int val : row) {
				if (val == 1) {
					count++;
				}
			}
		}
		return count;
	}
	
	public static void displayMatrix(int[][] matrix, String title) {
		System.out.println("---" + title + " ---");
		System.out.print("  ");
		for (char label : LABELS) {
			System.out.print(label + " ");
		}
		System.out.println();
		
		for (int i = 0; i < matrix.length; i++) {
			System.out.print(LABELS[i] + " ");
			for (int j = 0; j < matrix[i].length; j++) {
				System.out.print(matrix[i][j] + " ");
			}
			System.out.println();
		}
	}
}

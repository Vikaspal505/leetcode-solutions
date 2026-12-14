class Solution {
    public int countPyramids(int[][] grid) {
        int rows = grid.length;
        int cols = grid[0].length;
      
        // dp[i][j] represents the maximum height of pyramid/inverse pyramid with apex at (i, j)
        int[][] dp = new int[rows][cols];
        int totalPyramids = 0;
      
        // Count regular pyramids (pointing downward)
        // Process from bottom to top to build pyramids upward
        for (int row = rows - 1; row >= 0; row--) {
            for (int col = 0; col < cols; col++) {
                if (grid[row][col] == 0) {
                    // Cannot form pyramid at empty cell
                    dp[row][col] = -1;
                } else if (row == rows - 1 || col == 0 || col == cols - 1) {
                    // Edge cells cannot be apex of pyramids (no space to expand)
                    dp[row][col] = 0;
                } else {
                    // Calculate maximum pyramid height based on three cells below
                    // Take minimum of lower-left, directly below, and lower-right cells, then add 1
                    dp[row][col] = Math.min(dp[row + 1][col - 1], 
                                   Math.min(dp[row + 1][col], 
                                           dp[row + 1][col + 1])) + 1;
                    // Add count of pyramids with apex at current position
                    totalPyramids += dp[row][col];
                }
            }
        }
      
        // Count inverse pyramids (pointing upward)
        // Process from top to bottom to build inverse pyramids downward
        for (int row = 0; row < rows; row++) {
            for (int col = 0; col < cols; col++) {
                if (grid[row][col] == 0) {
                    // Cannot form pyramid at empty cell
                    dp[row][col] = -1;
                } else if (row == 0 || col == 0 || col == cols - 1) {
                    // Edge cells cannot be apex of inverse pyramids (no space to expand)
                    dp[row][col] = 0;
                } else {
                    // Calculate maximum inverse pyramid height based on three cells above
                    // Take minimum of upper-left, directly above, and upper-right cells, then add 1
                    dp[row][col] = Math.min(dp[row - 1][col - 1], 
                                   Math.min(dp[row - 1][col], 
                                           dp[row - 1][col + 1])) + 1;
                    // Add count of inverse pyramids with apex at current position
                    totalPyramids += dp[row][col];
                }
            }
        }
      
        return totalPyramids;
    }
}

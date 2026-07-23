# pratyusha-polmarasettyo5
campus wifi mapper on by ising c language
#include <stdio.h>

int main(void)
{
    int signal[4][4] = {
        {-40, -45, -50, -60},
        {-35, -42, -48, -58},
        {-30, -38, -46, -55},
        {-28, -35, -40, -50}
    };

    int i, j;
    int max = signal[0][0];
    int row = 0;
    int col = 0;

    printf("===== CAMPUS WIFI STRENGTH MAPPER =====\n\n");
    printf("WiFi Signal Strength (dBm):\n\n");

    for(i = 0; i < 4; i++)
    {
        for(j = 0; j < 4; j++)
        {
            printf("%4d ", signal[i][j]);

            if(signal[i][j] > max)
            {
                max = signal[i][j];
                row = i;
                col = j;
            }
        }
        printf("\n");
    }

    printf("\n------------------------------------\n");
    printf("AI Router Placement Suggestion\n");
    printf("------------------------------------\n");
    printf("Best Router Position : Row %d, Column %d\n", row + 1, col + 1);
    printf("Strongest Signal     : %d dBm\n", max);

    return 0;
}

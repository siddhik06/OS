#include <iostream>
using namespace std;

int main() {
    int nb, np, block[20], proc[20], alloc[20];

    cout << "Blocks: ";
    cin >> nb;
    cout << "Block sizes: ";
    for (int i = 0; i < nb; i++) cin >> block[i];

    cout << "Processes: ";
    cin >> np;
    cout << "Process sizes: ";
    for (int i = 0; i < np; i++) cin >> proc[i];

    for (int i = 0; i < np; i++) {
        alloc[i] = -1;
        int worst = -1;
        for (int j = 0; j < nb; j++)
            if (block[j] >= proc[i] && (worst == -1 || block[j] > block[worst]))
                worst = j;
        if (worst != -1) {
            alloc[i] = worst;
            block[worst] -= proc[i];
        }
    }

    cout << "\nProcess\tSize\tBlock\n";
    for (int i = 0; i < np; i++) {
        cout << i + 1 << "\t" << proc[i] << "\t";
        if (alloc[i] != -1) cout << alloc[i] + 1;
        else cout << "Not Allocated";
        cout << endl;
    }
    return 0;
}
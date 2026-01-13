#include <iostream>
#include <string>
using namespace std;
void HW(int N) {
    for (int i=0;i<N;i++)
    cout << "hello " << endl;
}
int main(int argc, char* argv[])

{
    string opcja;
    int a = atoi(argv[1]);
    
    if(a>0)
    {
         HW(a);

    }
    else
        cout << "false" << endl;

    for (int i = 0; i < argc; i++) {
        if (strcmp(argv[i], "-d") == 0) {

            int a = atoi(argv[i + 1]);
            int b = atoi(argv[i + 2]);
            cout << "Wynik dodawania: " << a + b << endl;
        }
    }

    for (int i = 0; i < argc; i++) {
        if (strcmp(argv[i], "-o") == 0) {

            int a = atoi(argv[i + 1]);
            int b = atoi(argv[i + 2]);
            cout << "Wynik odejmowania: " << a - b << endl;
        }

    }

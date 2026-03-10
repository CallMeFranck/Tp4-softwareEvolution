2)
2.1) implementation of the algorithm Monte-carlos
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
int main(int argc, char* argv[]) {
    double x, y, z;
    int count = 0;

    // Seed based on current time
    time_t started = time(NULL);
    srand(started);

    // Random number of iterations between 1 and 10000
    int n = rand() % 10000 + 1;

    printf("Compiled on %s at %s\n", __DATE__, __TIME__);
    printf("Execution started on %s", ctime(&started));

    for (int i = 0; i < n; i++) {
        x = (double) rand() / RAND_MAX;
        y = (double) rand() / RAND_MAX;
        z = x * x + y * y;

        if (z <= 1.0)
            count++;
    }

    double pi = 4.0 * count / n;
    printf("The approximation of Pi using %d iterations is %f\n", n, pi);

    time_t stopped = time(NULL);
    printf("Execution stopped on %s", ctime(&stopped));

    return 0;
}
2.2) Monte‑Carlo π — Analyse et Reproductibilité
When the number of iterations n increases, the estimate of π becomes more accurate because the Monte‑Carlo method converges with more samples. At the same time, the execution time increases linearly since the algorithm performs one loop iteration per sample. This behavior is exactly what we expect: more points give a better approximation but require more computation.

2.3) Build‑Time Reproducibility
The program is not build‑time reproducible because the original version embeds the compilation date and time using __DATE__ and __TIME__, which change at every compilation and therefore modify the binary. As a result, the SHA‑512 checksum differs between builds. Removing these macros makes the program build‑time reproducible because the compiled binary becomes identical across compilations.

2.4. Run‑Time Reproducibility
The program is not runtime reproducible because it seeds the random number generator with time(NULL), producing a different random sequence at each execution. This changes both the number of iterations and the computed value of π. Using a fixed seed and a fixed number of iterations makes the program runtime reproducible, since every execution produces the same output

2.5)Full Reproducibility
To make the program both build‑time and run‑time reproducible, we must remove all compilation‑time metadata and use a fixed random seed and a fixed iteration count. This ensures that the binary is identical across compilations and that every execution produces the same numerical result, achieving complete reproducibility

3.3.1 Questions
1) The Monte Carlo program must accept two parameters: the number of iterations and the random seed. Both are needed for full build‑time and run‑time reproducibility
2) Listing 7 produces a much larger image because it includes the full build environment (GCC, tools).
Listing 8 is smaller thanks to multi‑stage builds that keep only the final binary.
3) The image from Listing 8 is still far larger than the standalone binary because it contains a minimal Linux system and runtime libraries. A binary alone is tiny; a container includes an OS layer.
4) It copies only the compiled binary from the build stage.
This is a good idea: it reduces image size and removes unnecessary build tools.
7)It transfers the entire container image (all layers + metadata).
This ensures others can run the exact same environment, but it does not guarantee they can rebuild the same image from the Containerfile.



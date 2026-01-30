#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct StringCluster {
  // getline parameters
  char *lineptr;
  size_t length;
  ssize_t read;
  // current
  size_t count;
  size_t capacity;

  char **vector;
};

struct StringCluster initialize(void) {

  struct StringCluster test = {0};
  test.capacity = 5;
  test.vector = malloc(test.capacity * sizeof(char *));
  return test;
}

void get_input(struct StringCluster *sc) {

  printf("Enter input: ");
  while ((sc->read = getline(&sc->lineptr, &sc->length, stdin)) != -1) {

    printf("Enter input: ");
    if (sc->read > 0 && sc->lineptr[sc->read - 1] == '\n') {
      sc->lineptr[sc->read - 1] = '\0';
      sc->read--;
    }

    if (strcmp(sc->lineptr, "print") == 0) {
      break;
    }

    if (sc->count == sc->capacity) {
      sc->capacity *= 2;
      char **tmp = realloc(sc->vector, sc->capacity * sizeof(char *));
      if (!tmp) {
        perror("realoc failed");
        break;
      }
      sc->vector = tmp;
    }
    sc->vector[sc->count] = malloc((size_t)sc->read + 1);
    if (!sc->vector[sc->count]) {
      perror("malloc");
      break;
    }
    memcpy(sc->vector[sc->count], sc->lineptr, (size_t)sc->read + 1);
    sc->count++;
  }
}

void print_and_free(struct StringCluster *sc) {
  for (int i = 0; i < sc->count; i++) {
    printf("%s\n", sc->vector[i]);

    free(sc->vector[i]);
  }
  free(sc->lineptr);
  free(sc->vector);
}
int main(void) {

  struct StringCluster main = initialize();

  if (!main.vector) {
    perror("malloc failed");
    return 1;
  }
  // get input string
  get_input(&main);
  // print and free
  print_and_free(&main);
  return 0;
}

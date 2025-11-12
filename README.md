# batalha-naval
trabalho batalha naval C

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <ctype.h>

#define BOARD_SIZE 10
#define MAX_SHIPS 5

const char *ROWS = "ABCDEFGHIJ";

typedef struct {
    const char *name;
    int size;
} ShipDef;

ShipDef SHIPS[MAX_SHIPS] = {
    {"Porta-aviões", 5},
    {"Navio-tanque", 4},
    {"Cruzador", 3},
    {"Submarino", 3},
    {"Destroyer", 2}
};

typedef struct {
    int r;
    int c;
} Coord;

typedef struct {
    Coord stack[100];
    int top;
} Stack;

void push(Stack *s, int r, int c) {
    if (s->top < 100) {
        s->stack[s->top].r = r;
        s->stack[s->top].c = c;
        s->top++;
    }
}

int pop(Stack *s, int *r, int *c) {
    if (s->top > 0) {
        s->top--;
        *r = s->stack[s->top].r;
        *c = s->stack[s->top].c;
        return 1;
    }
    return 0;
}

int stack_empty(Stack *s) {
    return s->top == 0;
}

void clear_board(char b[BOARD_SIZE][BOARD_SIZE]) {
    for (int r = 0; r < BOARD_SIZE; r++)
        for (int c = 0; c < BOARD_SIZE; c++)
            b[r][c] = '.';
}

int in_bounds(int r, int c) {
    return r >= 0 && r < BOARD_SIZE && c >= 0 && c < BOARD_SIZE;
}

void print_board(char b[BOARD_SIZE][BOARD_SIZE], int hide, const char *title) {
    if (title) printf("%s\n", title);
    printf("   ");
    for (int c = 1; c <= BOARD_SIZE; c++) printf(" %2d", c);
    printf("\n");
    for (int r = 0; r < BOARD_SIZE; r++) {
        printf(" %c ", ROWS[r]);
        for (int c = 0; c < BOARD_SIZE; c++) {
            char ch = b[r][c];
            if (hide && ch == 'S') ch = '.';
            printf("  %c", ch);
        }
        printf("\n");
    }
}

int can_place(char b[BOARD_SIZE][BOARD_SIZE], int r, int c, int size, int horiz) {
    for (int i = 0; i < size; i++) {
        int rr = r + (horiz ? 0 : i);
        int cc = c + (horiz ? i : 0);
        if (!in_bounds(rr, cc) || b[rr][cc] != '.') return 0;
    }
    return 1;
}

void place_ship(char b[BOARD_SIZE][BOARD_SIZE], int r, int c, int size, int horiz) {
    for (int i = 0; i < size; i++) {
        int rr = r + (horiz ? 0 : i);
        int cc = c + (horiz ? i : 0);
        b[rr][cc] = 'S';
    }
}

void place_ships_random(char b[BOARD_SIZE][BOARD_SIZE]) {
    for (int s = 0; s < MAX_SHIPS; s++) {
        int ok = 0;
        while (!ok) {
            int horiz = rand() % 2;
            int r = rand() % BOARD_SIZE;
            int c = rand() % BOARD_SIZE;
            if (can_place(b, r, c, SHIPS[s].size, horiz)) {
                place_ship(b, r, c, SHIPS[s].size, horiz);
                ok = 1;
            }
        }
    }
}

void place_ships_manual(char b[BOARD_SIZE][BOARD_SIZE]) {
    char line[100];
    for (int s = 0; s < MAX_SHIPS; s++) {
        int placed = 0;
        while (!placed) {
            print_board(b, 0, "Seu tabuleiro:");
            printf("Coloque %s (tam %d): A5 H/V\n> ", SHIPS[s].name, SHIPS[s].size);
            if (!fgets(line, sizeof(line), stdin)) exit(0);
            for (char *p = line; *p; ++p) *p = toupper(*p);

            char row;
            int col;
            char dir;
            if (sscanf(line, " %c %d %c", &row, &col, &dir) < 3 &&
                sscanf(line, " %c%d%c", &row, &col, &dir) < 3) {
                printf("Inválido. Ex: A5 H\n");
                continue;
            }
            int r = strchr(ROWS, row) ? (strchr(ROWS, row) - ROWS) : -1;
            int c = col - 1;
            int horiz = (dir == 'H');
            if (r < 0 || c < 0 || c >= BOARD_SIZE) {
                printf("Fora do tabuleiro.\n");
                continue;
            }
            if (!can_place(b, r, c, SHIPS[s].size, horiz)) {
                printf("Não pode colocar aí.\n");
                continue;
            }
            place_ship(b, r, c, SHIPS[s].size, horiz);
            placed = 1;
        }
    }
} // ← ESSA CHAVE FINAL FALTAVA

int all_sunk(char b[BOARD_SIZE][BOARD_SIZE]) {
    for (int r = 0; r < BOARD_SIZE; r++)
        for (int c = 0; c < BOARD_SIZE; c++)
            if (b[r][c] == 'S') return 0;
    return 1;
}

int attack(char b[BOARD_SIZE][BOARD_SIZE], int r, int c) {
    if (!in_bounds(r, c)) return -1;
    if (b[r][c] == 'S') { b[r][c] = 'X'; return 1; }
    if (b[r][c] == '.') { b[r][c] = 'o'; return 0; }
    return -2;
}

void parse_coord(const char *in, int *r, int *c) {
    char row;
    int col;
    if (sscanf(in, " %c%d", &row, &col) >= 2) {
        row = toupper(row);
        *r = strchr(ROWS, row) ? (strchr(ROWS, row) - ROWS) : -1;
        *c = col - 1;
    } else *r = *c = -1;
}

int cpu_choose_target(char b[BOARD_SIZE][BOARD_SIZE], Stack *targets, int *r, int *c) {
    if (!stack_empty(targets)) {
        while (!stack_empty(targets)) {
            if (pop(targets, r, c) && in_bounds(*r, *c) && 
               (b[*r][*c] == '.' || b[*r][*c] == 'S'))
                return 1;
        }
    }
    int tries = 0;
    while (tries < 10000) {
        int rr = rand() % BOARD_SIZE;
        int cc = rand() % BOARD_SIZE;
        if (b[rr][cc] == '.' || b[rr][cc] == 'S') {
            *r = rr;
            *c = cc;
            return 1;
        }
        tries++;
    }
    return 0;
}

int main() {
    srand(time(NULL));
    char player[BOARD_SIZE][BOARD_SIZE], cpu[BOARD_SIZE][BOARD_SIZE];
    clear_board(player);
    clear_board(cpu);

    printf("=== Batalha Naval (CPU inteligente) ===\n");
    printf("Deseja posicionar manualmente? (S/N): ");
    char line[100];
    fgets(line, 100, stdin);
    if (toupper(line[0]) == 'S') place_ships_manual(player);
    else place_ships_random(player);
    place_ships_random(cpu);

    Stack cpu_targets = {.top = 0};
    int player_turn = 1;

    while (1) {
        if (player_turn) {
            print_board(player, 0, "Seu tabuleiro:");
            print_board(cpu, 1, "Inimigo:");
            printf("Ataque (A5) ou SAIR: ");
            if (!fgets(line, sizeof(line), stdin)) break;
            if (strncasecmp(line, "SAIR", 4) == 0) break;
            int r, c;
            parse_coord(line, &r, &c);
            if (!in_bounds(r, c)) { printf("Coord inválida.\n"); continue; }
            int res = attack(cpu, r, c);
            if (res == 1) {
                printf("Acertou em %c%d!\n", ROWS[r], c + 1);
                if (all_sunk(cpu)) { printf("Você venceu!\n"); break; }
            } else if (res == 0) {
                printf("Água.\n");
                player_turn = 0;
            } else if (res == -2) printf("Já atacado.\n");
        } else {
            int r, c;
            if (!cpu_choose_target(player, &cpu_targets, &r, &c)) break;
            int res = attack(player, r, c);
            if (res == 1) {
                printf("CPU acertou em %c%d!\n", ROWS[r], c + 1);
                if (all_sunk(player)) { printf("Você perdeu!\n"); break; }
                push(&cpu_targets, r - 1, c);
                push(&cpu_targets, r + 1, c);
                push(&cpu_targets, r, c - 1);
                push(&cpu_targets, r, c + 1);
            } else if (res == 0) {
                printf("CPU errou em %c%d.\n", ROWS[r], c + 1);
                player_turn = 1;
            }
        }
    }

    printf("Fim de jogo.\n");
    print_board(cpu, 0, "CPU final:");
    print_board(player, 0, "Seu tabuleiro final:");
    return 0;
}

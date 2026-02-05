#include <stdio.h>
#include <string.h>

#define TAM 10

/* Sub-rotina que exibe o menu */
void exibir_menu() {
    printf("\n===== MENU PRINCIPAL =====\n");
    printf("1 - Cadastrar notas\n");
    printf("2 - Exibir relatorio\n");
    printf("3 - Sair\n");
    printf("Escolha uma opcao: ");
}

/* Sub-rotina para cadastrar nomes e notas */
void cadastrar_notas(char nomes[][50], float notas[], int tamanho) {
    int i;

    for (i = 0; i < tamanho; i++) {
        printf("\nAluno %d\n", i + 1);

        printf("Digite o nome: ");
        getchar(); // limpa o buffer
        fgets(nomes[i], 50, stdin);
        nomes[i][strcspn(nomes[i], "\n")] = '\0'; // remove o \n

        do {
            printf("Digite a nota (0 a 10): ");
            scanf("%f", &notas[i]);

            if (notas[i] < 0 || notas[i] > 10) {
                printf("Nota invalida! Digite um valor entre 0 e 10.\n");
            }
        } while (notas[i] < 0 || notas[i] > 10);
    }

    printf("\nCadastro realizado com sucesso!\n");
}

/* Funcao que calcula a media da turma */
float calcular_media(float notas[], int tamanho) {
    int i;
    float soma = 0;

    for (i = 0; i < tamanho; i++) {
        soma += notas[i];
    }

    return soma / tamanho;
}

/* Sub-rotina para exibir o relatorio */
void exibir_relatorio(char nomes[][50], float notas[], int tamanho) {
    int i;
    float media = calcular_media(notas, tamanho);

    printf("\n===== RELATORIO DA TURMA =====\n");

    for (i = 0; i < tamanho; i++) {
        printf("Aluno: %s | Nota: %.2f | Status: ",
               nomes[i], notas[i]);

        if (notas[i] >= 6.0) {
            printf("Aprovado\n");
        } else {
            printf("Reprovado\n");
        }
    }

    printf("\nMedia da turma: %.2f\n", media);
}

/* Funcao principal */
int main() {
    char nomes[TAM][50];
    float notas[TAM];
    int opcao;
    int dados_cadastrados = 0;

    do {
        exibir_menu();
        scanf("%d", &opcao);

        switch (opcao) {
            case 1:
                cadastrar_notas(nomes, notas, TAM);
                dados_cadastrados = 1;
                break;

            case 2:
                if (dados_cadastrados) {
                    exibir_relatorio(nomes, notas, TAM);
                } else {
                    printf("\nPrimeiro cadastre os dados!\n");
                }
                break;

            case 3:
                printf("\nEncerrando o sistema...\n");
                break;

            default:
                printf("\nOpcao invalida!\n");
        }

    } while (opcao != 3);

    return 0;
}

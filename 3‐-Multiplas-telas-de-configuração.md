### Encontrar o Enum que define cada uma dessas variações.

Em `packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java` encontra-se o `enum Stage` com as variações.

<img width="328" alt="image" src="https://github.com/bonfimr/Hands-On-Android/assets/46450292/98c1a54a-042e-46d4-a729-51345f81b2f3">


### Encontrar a função que faz a troca de cada variação.

Em `protected void updateStage(Stage stage)` no arquivo `packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java` encontra-se um `switch case` para cada variação

<img width="317" alt="image" src="https://github.com/bonfimr/Hands-On-Android/assets/46450292/405f7ab2-734c-4fac-8717-d2004ea299ce">

### Alunos responsáveis

- Lucas José de Souza Batista
# Descreva qual é a função que faz a troca de activities

A função que faz a troca de activities é a `getIntentForUnlockMethod` com base no parâmetro quality que ela recebe. Ela compara a quality recebida com as qualities declaradas na classe DevicePolicyManager e chama a função `getLock*Intent` equivalente.

```java
         private Intent getIntentForUnlockMethod(int quality) {
             Intent intent = null;
             if (quality >= DevicePolicyManager.PASSWORD_QUALITY_MANAGED) {
                 intent = getLockManagedPasswordIntent(mUserPassword);
             } else if (quality >= DevicePolicyManager.PASSWORD_QUALITY_NUMERIC) {
                 intent = getLockPasswordIntent(quality);
             } else if (quality == DevicePolicyManager.PASSWORD_QUALITY_SOMETHING) {
                 intent = getLockPatternIntent();
             } else if (quality == DevicePolicyManager.PASSWORD_QUALITY_SOMETHING_DEVTITANS) {
                 intent = getLockDevtitansIntent();
             }
             return intent;
         }
```

# Mostre um print e uma breve descrição da classe que controla a tela de configurações do método de desbloqueio padrão

<a href="https://ibb.co/0rBQ2Zx"><img src="https://i.ibb.co/7KgbCVq/Captura-de-tela-2024-07-17-232913.png" alt="Captura-de-tela-2024-07-17-232913" border="0"></a>

A classe controladora do `ScreenLockGeneric` é a responsável por gerenciar os tipos de bloqueio de telas disponíveis e as suas visibilidades. É dito no comentário da classe que ela também é responsável por aplicar as medidas de seguranças referentes aos métodos. (complexidade mínima das senhas, restrições de usuário). 

# Alunos responsáveis
* Lucas José de Souza Batista
* Ricardo Augusto Silva Bonfim
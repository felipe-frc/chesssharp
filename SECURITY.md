# Política de segurança

## Relatar uma vulnerabilidade

Se você identificar uma vulnerabilidade no ChessSharp, reporte-a de forma responsável. Se a opção **Report a vulnerability** estiver disponível na [aba Security do repositório](https://github.com/felipe-frc/chesssharp/security), utilize-a para enviar um relato privado ao mantenedor.

Caso a opção não esteja disponível, abra uma issue solicitando um canal privado de contato, sem expor detalhes técnicos sensíveis, código de exploração ou credenciais.

Inclua no relato privado:

- Versão do ChessSharp e plataforma afetada (Console, WPF ou Web).
- Descrição do impacto e condições necessárias para reproduzir o problema.
- Passos mínimos de reprodução, usando dados fictícios.
- Sugestão de mitigação, quando houver.

Não publique dados pessoais, tokens, chaves privadas ou informações que permitam explorar uma vulnerabilidade ainda não corrigida. Evite testar a aplicação publicada de forma que possa prejudicar terceiros ou a disponibilidade do serviço.

## Pré-requisitos e dependências

Use uma versão do SDK .NET com suporte de segurança e verifique periodicamente as atualizações das dependências. O projeto possui atualizações automatizadas via Dependabot; elas devem passar pela integração contínua antes da integração à branch principal.

Mantenha segredos, arquivos locais de ambiente e chaves de assinatura fora do Git. Caso uma credencial seja exposta, sua revogação e rotação são necessárias mesmo após removê-la do repositório.

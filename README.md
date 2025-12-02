# commands/guess.py

from luffa_bot_sdk import CommandRouter, Message
from endless_sdk import EndlessClient

router = CommandRouter()

# Configura o cliente on-chain
client = EndlessClient(
    rpc_url="https://testnet.endlesschain.io",
    private_key="SUA_PRIVATE_KEY_AQUI"
)

# Endereço do contrato guess_number
CONTRACT_ADDR = "0xSEU_CONTRATO"
MODULE_NAME = "guess_number"
FUNC_NAME = "guess"

@router.command("guess")
async def guess_number_cmd(msg: Message):
    try:
        parts = msg.text.strip().split()
        if len(parts) < 2:
            return await msg.reply("❗ Use: /guess 7\nAdivinhe um número de 1 a 10!")

        number = int(parts[1])

        result = client.call_contract(
            address=CONTRACT_ADDR,
            module=MODULE_NAME,
            function=FUNC_NAME,
            args=[number]
        )

        if result["success"]:
            await msg.reply(f"🎉 Você acertou! O número era realmente **{number}**!")
        else:
            await msg.reply("😢 Errou! Tente novamente!")

    except Exception as e:
        await msg.reply(f"⚠️ Erro: {e}")

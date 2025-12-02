from luffa_bot_sdk import CommandRouter, Message
from endless_sdk import EndlessClient

router = CommandRouter()

client = EndlessClient(
    rpc_url="https://testnet.endlesschain.io",
    private_key="SUA_PRIVATE_KEY_AQUI"
)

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

        # Debug opcional
        # await msg.reply(f"Debug: {result}")

        if "success" in result and result["success"]:
            await msg.reply(f"🎉 Você acertou! O número era **{number}**!")
        else:
            await msg.reply("😬 Errou! Tente novamente!")

    except Exception as e:
        await msg.reply(f"⚠️ Erro: {e}")

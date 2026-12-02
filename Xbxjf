import discord
from discord.ext import commands
from discord.ui import Button, View
import asyncio

# === CONFIG ===
TOKEN = "MTU3Nzc4OTg4NzYxMDg4NDMwNg.GKkUK2.e_K7HQlbZPRYWp81z8WZNWgavCRZvGje7tCgs0"
WELCOME_CHANNEL_ID = 1577790081542914132
INVITE_LINK = "https://discord.gg/HuBvUXT4s"

# Règlement (sans emoji)
REGLEMENT = """
Règlement du serveur

1. Respectez les Conditions d'Utilisation de Discord et de Fortnite.
2. Aucun contenu illégal, haineux, discriminatoire ou inapproprié.
3. Interdiction de spam, de publicité non autorisée et de harcèlement.
4. Respectez tous les membres et le staff.
5. Les discussions doivent rester dans le cadre autorisé par les ToS de Fortnite.
6. Toute violation peut entraîner un avertissement, un mute ou un ban.

En cliquant sur le bouton ci-dessous, vous confirmez avoir lu et accepté ce règlement.
"""

intents = discord.Intents.default()
intents.members = True
intents.message_content = True

bot = commands.Bot(command_prefix="!", intents=intents)

class ConfirmView(View):
    def __init__(self):
        super().__init__(timeout=None)

    @discord.ui.button(label="Je confirme avoir lu", style=discord.ButtonStyle.green, custom_id="confirm_rules")
    async def confirm_button(self, interaction: discord.Interaction, button: Button):
        try:
            await interaction.user.send(f"Merci d'avoir confirmé.\nVoici le lien du serveur : {INVITE_LINK}")
            await interaction.response.send_message("Le lien t'a été envoyé en message privé.", ephemeral=True)
        except discord.Forbidden:
            await interaction.response.send_message(
                f"Impossible de t'envoyer un message privé. Voici le lien : {INVITE_LINK}",
                ephemeral=True
            )

@bot.event
async def on_ready():
    print(f"Connecté en tant que {bot.user}")

@bot.event
async def on_member_join(member: discord.Member):
    channel = bot.get_channel(WELCOME_CHANNEL_ID)
    if channel is None:
        return

    # 1. Ghost ping
    try:
        ping_msg = await channel.send(f"{member.mention}")
        await asyncio.sleep(3)
        await ping_msg.delete()
    except Exception as e:
        print(f"Erreur ghost ping : {e}")

    # 2. Embed + Bouton
    embed = discord.Embed(
        title="Bienvenue",
        description="Nous respectons les ToS et les règlements de Fortnite.\n\n" + REGLEMENT,
        color=0x5865F2
    )
    embed.timestamp = discord.utils.utcnow()

    view = ConfirmView()

    try:
        await channel.send(embed=embed, view=view)
    except Exception as e:
        print(f"Erreur envoi embed : {e}")

bot.run(TOKEN)

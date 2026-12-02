
const {
  Client,
  GatewayIntentBits,
  EmbedBuilder
} = require("discord.js");

const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent,
    GatewayIntentBits.GuildMembers
  ]
});

client.once("ready", () => {
  console.log("SHOP CÀY PRO đã online!");
});

client.on("messageCreate", async (message) => {
  if (message.author.bot) return;

  if (message.content === "!menu") {
    const embed = new EmbedBuilder()
      .setTitle("🛒 SHOP CÀY PRO")
      .setColor("#ff0000")
      .setDescription(
        "🛒 !shop - Xem dịch vụ\n" +
        "💰 !gia - Xem bảng giá\n" +
        "🎫 !ticket - Hỗ trợ\n" +
        "🪙 !daily - Điểm danh\n" +
        "📊 !rank - Xem điểm"
      );

    await message.reply({ embeds: [embed] });
  }

  if (message.content === "!shop") {
    await message.reply("🛒 Chào mừng đến SHOP CÀY PRO!");
  }

  if (message.content === "!gia") {
    await message.reply("💰 Liên hệ Admin để xem bảng giá!");
  }
});

client.login(process.env.DISCORD_TOKEN);

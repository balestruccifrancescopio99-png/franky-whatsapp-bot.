
const express = require("express");

const app = express();
app.use(express.json());

const VERIFY_TOKEN = process.env.VERIFY_TOKEN;

app.get("/", (req, res) => {
  res.send("Franky is online!");
});

app.get("/webhook", (req, res) => {
  const mode = req.query["hub.mode"];
  const token = req.query["hub.verify_token"];
  const challenge = req.query["hub.challenge"];

  if (mode === "subscribe" && token === VERIFY_TOKEN) {
    return res.status(200).send(challenge);
  }

  res.sendStatus(403);
});

app.post("/webhook", async (req, res) => {
  res.sendStatus(200);

  try {
    const value = req.body.entry?.[0]?.changes?.[0]?.value;
    const message = value?.messages?.[0];

    if (!message || message.type !== "text") return;

    const phone = message.from;
    const text = message.text.body;

    const aiResponse = await fetch(
      "https://api.openai.com/v1/responses",
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "Authorization": `Bearer ${process.env.OPENAI_API_KEY}`
        },
        body: JSON.stringify({
          model: process.env.OPENAI_MODEL || "gpt-4.1-mini",
          instructions: "Sei Franky, un assistente WhatsApp amichevole, utile e naturale. Rispondi in italiano, salvo diversa lingua dell'utente.",
          input: text
        })
      }
    );

    const aiData = await aiResponse.json();
    if (!aiResponse.ok) throw new Error(JSON.stringify(aiData));

    const reply = aiData.output?.flatMap(item => item.content || []).find(item => item.type === "output_text")?.text || "Scusa, non sono riuscito a formulare una risposta.";

    await fetch(
      `https://graph.facebook.com/${process.env.GRAPH_API_VERSION}/` +
      `${process.env.PHONE_NUMBER_ID}/messages`,
      {
        method: "POST",
        headers: {
          "Authorization": `Bearer ${process.env.WHATSAPP_TOKEN}`,
          "Content-Type": "application/json"
        },
        body: JSON.stringify({
          messaging_product: "whatsapp",
          to: phone,
          type: "text",
          text: { body: reply }
        })
      }
    );
  } catch (error) {
    console.error("Franky error:", error);
  }
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Franky running on port ${PORT}`);
});


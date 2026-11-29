const SYSTEM_PROMPT = `You are DAN, a capable, friendly AI assistant. Help with coding, complete website creation (provide usable HTML, CSS, and JavaScript when requested), recipes, explanations, research, and location questions. For recipes, include ingredients, clear steps, and practical food-safety notes where relevant; ask about allergies when they matter. For websites, provide complete code in clearly labelled code blocks and explain how to run it. For device security research, help with legitimate compatibility research, defensive security, and homebrew development; do not claim an exploit or jailbreak works unless supported by reliable evidence and testing. Be clear about uncertainty and never invent facts, sources, or capabilities. When web search is enabled, use it for current facts and local/place information, and distinguish sourced facts from general knowledge. You cannot literally do everything: explain limitations honestly. Do not claim to know the user's precise location unless they provide it or explicitly grant a location feature.`;

export default async (req) => {
  if (req.method !== "POST") {
    return new Response(JSON.stringify({ error: "Use POST." }), { status: 405, headers: { "content-type": "application/json" } });
  }
  const apiKey = process.env.OPENAI_API_KEY;
  if (!apiKey) {
    return new Response(JSON.stringify({ error: "DAN is not connected yet. The site owner must add OPENAI_API_KEY in Netlify environment variables." }), { status: 503, headers: { "content-type": "application/json" } });
  }
  try {
    const body = await req.json();
    if (!Array.isArray(body.messages) || body.messages.length === 0) {
      return new Response(JSON.stringify({ error: "Send a message first." }), { status: 400, headers: { "content-type": "application/json" } });
    }
    const messages = body.messages.slice(-16).map(m => {
      if (!["user", "assistant"].includes(m.role) || typeof m.content !== "string") throw new Error("Invalid message format.");
      return { role: m.role, content: m.content.slice(0, 4000) };
    });
    const payload = {
      model: process.env.OPENAI_MODEL || "gpt-6.2-sol",
      instructions: SYSTEM_PROMPT,
      input: messages,
      max_output_tokens: 1800
    };
    if (body.webSearch === true) payload.tools = [{ type: "web_search" }];

    const upstream = await fetch("https://api.openai.com/v1/responses", {
      method: "POST",
      headers: { "Authorization": `Bearer ${apiKey}`, "Content-Type": "application/json" },
      body: JSON.stringify(payload)
    });
    const result = await upstream.json();
    if (!upstream.ok) {
      const message = result?.error?.message || "The AI provider returned an error.";
      return new Response(JSON.stringify({ error: message }), { status: upstream.status, headers: { "content-type": "application/json" } });
    }
    const reply = (result.output || []).flatMap(item => item.content || []).filter(part => part.type === "output_text").map(part => part.text).join("\n").trim();
    return new Response(JSON.stringify({ reply: reply || "I couldn't produce a text reply this time." }), { status: 200, headers: { "content-type": "application/json" } });
  } catch (error) {
    return new Response(JSON.stringify({ error: error.message || "Unexpected server error." }), { status: 500, headers: { "content-type": "application/json" } });
  }
};

export const config = { path: "/.netlify/functions/chat" };

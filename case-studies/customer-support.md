# Case Study: AI Customer Support Agent

> How production AI customer support systems handle multi-turn conversations, tool routing, and escalation.

## Overview

AI customer support agents are among the most widely deployed AI agent systems in 2025-2026.
Companies like Intercom, Zendesk, Sierra, and Ada have shipped production agents that handle
millions of customer interactions daily. These agents combine RAG (for product knowledge),
tool use (for order lookup, refunds, ticket creation), multi-turn memory, and human handoff.

The key challenge: handling the long tail of customer requests gracefully while maintaining
brand voice, compliance, and customer satisfaction.

## Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                Customer Support Agent Architecture                    │
│                                                                       │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    Customer Interface                           │  │
│  │                                                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │  │
│  │  │ Web Chat │  │ Email    │  │ Phone    │  │ Social Media │  │  │
│  │  │ Widget   │  │ Gateway  │  │ (Voice)  │  │ (Messenger)  │  │  │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┬───────┘  │  │
│  └───────┼──────────────┼──────────────┼───────────────┼──────────┘  │
│          └──────────────┼──────────────┘               │             │
│                         ▼                              │             │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    Intent Classifier                            │  │
│  │                                                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │  │
│  │  │ Order    │  │ Product  │  │ Account  │  │ Billing /    │  │  │
│  │  │ Inquiry  │  │ Question │  │ Issue    │  │ Payment      │  │  │
│  │  │ [25%]    │  │ [30%]    │  │ [15%]    │  │ [20%]        │  │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────────┘  │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │  │
│  │  │Technical │  │ Return / │  │ General  │  │ Escalation   │  │  │
│  │  │ Support  │  │ Refund   │  │ FAQ      │  │ Request      │  │  │
│  │  │ [5%]     │  │ [3%]     │  │ [1%]     │  │ [1%]         │  │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────────┘  │  │
│  └──────────────────────────┬─────────────────────────────────────┘  │
│                             │                                        │
│                             ▼                                        │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    Agent Orchestrator                           │  │
│  │                                                               │  │
│  │  ┌──────────────────────────────────────────────────────┐    │  │
│  │  │              Conversation Manager                     │    │  │
│  │  │  - State tracking (open, pending, resolved)          │    │  │
│  │  │  - Turn counter & quality score                      │    │  │
│  │  │  - Sentiment monitoring                              │    │  │
│  │  │  - Escalation triggers                               │    │  │
│  │  └──────────────────────────────────────────────────────┘    │  │
│  │                                                               │  │
│  │  ┌──────────────────────────────────────────────────────┐    │  │
│  │  │              Tool Router                              │    │  │
│  │  │                                                       │    │  │
│  │  │  Order Inquiry ──▶ CRM Lookup Tool                   │    │  │
│  │  │  Product Q    ──▶ Knowledge Base RAG                 │    │  │
│  │  │  Refund       ──▶ Payment API + Approval Workflow    │    │  │
│  │  │  Tech Support ──▶ Troubleshoot KB + Ticket Create    │    │  │
│  │  │  Account      ──▶ Account Service API                │    │  │
│  │  │  Escalation   ──▶ Human Agent Queue                  │    │  │
│  │  └──────────────────────────────────────────────────────┘    │  │
│  └──────────────────────────┬─────────────────────────────────────┘  │
│                             │                                        │
│                             ▼                                        │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    Backend Services                             │  │
│  │                                                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │  │
│  │  │ CRM      │  │ Payment  │  │ Ticket   │  │ Knowledge    │  │  │
│  │  │ System   │  │ Gateway  │  │ System   │  │ Base         │  │  │
│  │  │ (Orders, │  │ (Refunds,│  │ (Zendesk,│  │ (Product     │  │  │
│  │  │  Users)  │  │  Invcs)  │  │  Jira)   │  │  Docs, FAQ)  │  │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────────┘  │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                       │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    Quality & Compliance                         │  │
│  │                                                               │  │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌─────────────┐  │  │
│  │  │ Response Filter  │  │ PII Redaction    │  │ Brand Voice │  │  │
│  │  │ (no harmful out) │  │ (names, cards)   │  │ Checker     │  │  │
│  │  └──────────────────┘  └──────────────────┘  └─────────────┘  │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

## Conversation Flow

```
Customer: "I ordered a laptop 3 days ago and haven't received shipping info"

Agent Internal Processing:
  1. Intent: Order Inquiry (confidence: 0.95)
  2. Entities: product=laptop, timeframe=3 days ago, issue=no shipping info
  3. Sentiment: slightly frustrated (not angry)
  4. Tool needed: CRM order lookup

Agent → Tool: lookup_orders(customer_id=C123, product=laptop, status=last_7_days)
Tool → Agent: Order #7891, status: Processing, estimated ship: tomorrow

Agent: "I found your order #7891 for the laptop. It's currently being processed
        and is scheduled to ship tomorrow. You'll receive a tracking number via
        email once it ships. Is there anything else I can help with?"

Customer: "Can I cancel it?"

Agent Internal Processing:
  1. Intent: Cancellation Request
  2. Sentiment: neutral (considering options)
  3. Policy check: order still in Processing → cancellation allowed
  4. Tool needed: cancellation request

Agent: "Yes, since the order hasn't shipped yet, I can cancel it for you.
        Would you like me to proceed with cancelling order #7891?
        You'll receive a full refund within 3-5 business days."
```

## Implementation

```python
"""
Customer Support Agent — Production-grade multi-turn support system.
Demonstrates intent classification, tool routing, and escalation logic.
"""

from __future__ import annotations

import json
import re
import time
from dataclasses import dataclass, field
from enum import Enum
from typing import Any, Callable


# ---------------------------------------------------------------------------
# Conversation state
# ---------------------------------------------------------------------------

class ConversationState(Enum):
    ACTIVE = "active"
    WAITING = "waiting"
    RESOLVED = "resolved"
    ESCALATED = "escalated"


class Sentiment(Enum):
    POSITIVE = "positive"
    NEUTRAL = "neutral"
    FRUSTRATED = "frustrated"
    ANGRY = "angry"


@dataclass
class Message:
    role: str               # "customer" or "agent"
    content: str
    timestamp: float = field(default_factory=time.time)
    metadata: dict[str, Any] = field(default_factory=dict)


@dataclass
class ConversationContext:
    """Full context for a support conversation."""
    conversation_id: str
    customer_id: str
    customer_name: str = ""
    messages: list[Message] = field(default_factory=list)
    state: ConversationState = ConversationState.ACTIVE
    turn_count: int = 0
    sentiment: Sentiment = Sentiment.NEUTRAL
    current_intent: str = ""
    entities: dict[str, str] = field(default_factory=dict)
    tools_called: list[str] = field(default_factory=list)
    escalation_reason: str = ""

    def add_message(self, role: str, content: str) -> None:
        self.messages.append(Message(role=role, content=content))
        self.turn_count += 1

    def get_history(self, last_n: int = 5) -> list[dict[str, str]]:
        return [
            {"role": m.role, "content": m.content}
            for m in self.messages[-last_n:]
        ]


# ---------------------------------------------------------------------------
# Intent classification
# ---------------------------------------------------------------------------

@dataclass
class Intent:
    name: str
    confidence: float
    requires_tool: bool = False
    tool_name: str = ""
    escalation_threshold: float = 0.0  # sentiment threshold for auto-escalation


class IntentClassifier:
    """Classifies customer messages into intents."""

    INTENTS = {
        "order_inquiry": Intent(
            name="order_inquiry", confidence=0.0,
            requires_tool=True, tool_name="crm_lookup",
        ),
        "product_question": Intent(
            name="product_question", confidence=0.0,
            requires_tool=True, tool_name="knowledge_base",
        ),
        "refund_request": Intent(
            name="refund_request", confidence=0.0,
            requires_tool=True, tool_name="payment_api",
            escalation_threshold=0.7,
        ),
        "technical_support": Intent(
            name="technical_support", confidence=0.0,
            requires_tool=True, tool_name="troubleshoot_kb",
        ),
        "account_issue": Intent(
            name="account_issue", confidence=0.0,
            requires_tool=True, tool_name="account_service",
        ),
        "cancellation": Intent(
            name="cancellation", confidence=0.0,
            requires_tool=True, tool_name="crm_lookup",
            escalation_threshold=0.8,
        ),
        "escalation": Intent(
            name="escalation", confidence=0.0,
            requires_tool=True, tool_name="human_queue",
        ),
    }

    KEYWORD_MAP = {
        "order": ["order", "shipping", "delivery", "tracking", "shipped", "package"],
        "product": ["product", "feature", "how to", "what is", "compatible", "spec"],
        "refund": ["refund", "money back", "charge", "billing", "overcharged"],
        "technical": ["not working", "error", "bug", "crash", "broken", "issue"],
        "account": ["account", "password", "login", "email", "profile", "settings"],
        "cancel": ["cancel", "stop", "unsubscribe", "terminate"],
        "escalate": ["speak to human", "manager", "supervisor", "real person", "agent"],
    }

    def classify(self, text: str, context: ConversationContext) -> tuple[str, float]:
        """Classify the intent of a customer message."""
        text_lower = text.lower()
        scores: dict[str, float] = {}

        for intent_key, keywords in self.KEYWORD_MAP.items():
            score = sum(1 for kw in keywords if kw in text_lower)
            if score > 0:
                scores[intent_key] = score / len(keywords)

        if not scores:
            return "general_question", 0.5

        best = max(scores, key=scores.get)  # type: ignore[arg-type]
        confidence = min(scores[best] * 2, 1.0)

        # Map to intent name
        intent_map = {
            "order": "order_inquiry",
            "product": "product_question",
            "refund": "refund_request",
            "technical": "technical_support",
            "account": "account_issue",
            "cancel": "cancellation",
            "escalate": "escalation",
        }

        return intent_map.get(best, "general_question"), confidence


# ---------------------------------------------------------------------------
# Sentiment analyzer
# ---------------------------------------------------------------------------

class SentimentAnalyzer:
    """Simple rule-based sentiment analysis."""

    ANGRY_WORDS = {"angry", "furious", "unacceptable", "terrible", "worst", "scam", "fraud"}
    FRUSTRATED_WORDS = {"frustrated", "annoyed", "waiting", "still", "again", "disappointed"}
    POSITIVE_WORDS = {"thank", "great", "awesome", "love", "excellent", "perfect", "appreciate"}

    def analyze(self, text: str) -> Sentiment:
        text_lower = set(text.lower().split())
        if text_lower & self.ANGRY_WORDS:
            return Sentiment.ANGRY
        if text_lower & self.FRUSTRATED_WORDS:
            return Sentiment.FRUSTRATED
        if text_lower & self.POSITIVE_WORDS:
            return Sentiment.POSITIVE
        return Sentiment.NEUTRAL


# ---------------------------------------------------------------------------
# Support tools
# ---------------------------------------------------------------------------

class CRMLookupTool:
    """Look up customer orders and account info."""

    # Mock database
    ORDERS = {
        "C123": [
            {"order_id": "7891", "product": "Laptop Pro 16", "status": "Processing",
             "date": "2026-08-15", "total": "$1,299.00"},
            {"order_id": "7850", "product": "USB-C Hub", "status": "Delivered",
             "date": "2026-08-10", "total": "$49.99"},
        ]
    }

    def execute(self, customer_id: str, query_type: str = "orders") -> dict[str, Any]:
        orders = self.ORDERS.get(customer_id, [])
        return {
            "customer_id": customer_id,
            "orders": orders,
            "total_orders": len(orders),
        }


class KnowledgeBaseTool:
    """Search the product knowledge base via RAG."""

    KB = {
        "battery": "Laptop Pro 16 battery life: Up to 18 hours. Charge via USB-C (65W minimum).",
        "warranty": "All products include a 1-year limited warranty. Extended warranty available.",
        "returns": "30-day return policy. Items must be in original packaging. Free return shipping.",
        "setup": "Quick setup: Power on → Connect WiFi → Sign in → Update software.",
    }

    def execute(self, query: str) -> str:
        query_lower = query.lower()
        for keyword, answer in self.KB.items():
            if keyword in query_lower:
                return answer
        return "Please visit our help center at help.example.com for detailed documentation."


class PaymentTool:
    """Process refunds and billing operations."""

    def execute(self, action: str, order_id: str, amount: str = "") -> dict[str, Any]:
        if action == "refund":
            return {
                "status": "approved",
                "order_id": order_id,
                "refund_amount": amount or "$1,299.00",
                "estimated_days": "3-5 business days",
                "reference": f"REF-{order_id}-{int(time.time())}",
            }
        return {"status": "unknown_action", "action": action}


class TicketTool:
    """Create support tickets for human follow-up."""

    def execute(self, customer_id: str, subject: str, priority: str = "normal",
                details: str = "") -> dict[str, Any]:
        ticket_id = f"TKT-{int(time.time()) % 100000}"
        return {
            "ticket_id": ticket_id,
            "status": "created",
            "priority": priority,
            "estimated_response": "24 hours",
        }


# ---------------------------------------------------------------------------
# Escalation logic
# ---------------------------------------------------------------------------

class EscalationManager:
    """Determines when to escalate to a human agent."""

    ESCALATION_TRIGGERS = {
        "sentiment_angry": True,
        "sentiment_frustrated_after_3_turns": True,
        "explicit_escalation_request": True,
        "failed_tool_after_2_retries": True,
        "policy_exception_needed": True,
        "sensitive_topic": True,  # legal, medical, etc.
    }

    def should_escalate(self, context: ConversationContext,
                        tool_failed: bool = False) -> tuple[bool, str]:
        """Check if the conversation should be escalated."""

        if context.sentiment == Sentiment.ANGRY:
            return True, "Customer sentiment: angry"

        if context.sentiment == Sentiment.FRUSTRATED and context.turn_count >= 3:
            return True, "Customer frustrated after multiple turns"

        if context.current_intent == "escalation":
            return True, "Customer explicitly requested human agent"

        if tool_failed:
            return True, "Required tool failed"

        # Check for repeated unresolved issues
        if context.turn_count > 8 and context.state == ConversationState.ACTIVE:
            return True, "Conversation too long without resolution"

        return False, ""


# ---------------------------------------------------------------------------
# Response generator
# ---------------------------------------------------------------------------

class ResponseGenerator:
    """Generates context-aware, brand-appropriate responses."""

    BRAND_VOICE = {
        "tone": "friendly, professional, empathetic",
        "greeting": "Hi {name}!",
        "closing": "Is there anything else I can help with?",
        "apology": "I'm sorry to hear about",
        "confirmation": "Just to confirm,",
    }

    def generate(
        self,
        context: ConversationContext,
        intent: str,
        tool_result: Any = None,
    ) -> str:
        """Generate a response based on context, intent, and tool results."""

        if intent == "order_inquiry" and tool_result:
            orders = tool_result.get("orders", [])
            if orders:
                order = orders[0]
                return (
                    f"I found your order #{order['order_id']} for {order['product']}. "
                    f"Current status: {order['status']}. "
                    f"{'It was placed on ' + order['date'] + '.'} "
                    f"How can I help you with this order?"
                )
            return "I couldn't find any recent orders for your account. Could you provide your order number?"

        if intent == "product_question" and tool_result:
            return f"Great question! {tool_result} Would you like more details?"

        if intent == "refund_request" and tool_result:
            if tool_result.get("status") == "approved":
                return (
                    f"I've processed your refund. Reference: {tool_result['reference']}. "
                    f"Amount: {tool_result['refund_amount']}. "
                    f"You should see it in {tool_result['estimated_days']}."
                )

        if intent == "cancellation":
            return (
                "I can help with that. Since your order hasn't shipped yet, "
                "I can cancel it for a full refund. Would you like me to proceed?"
            )

        if intent == "escalation":
            return (
                "I completely understand. Let me connect you with a specialist "
                "who can help you further. One moment please."
            )

        return (
            "I'd be happy to help! Could you provide a bit more detail "
            "about what you need assistance with?"
        )


# ---------------------------------------------------------------------------
# Main support agent
# ---------------------------------------------------------------------------

class CustomerSupportAgent:
    """
    Production customer support agent orchestrator.
    """

    def __init__(self, llm: Callable[[str], str] | None = None) -> None:
        self.classifier = IntentClassifier()
        self.sentiment = SentimentAnalyzer()
        self.escalation = EscalationManager()
        self.responder = ResponseGenerator()
        self.llm = llm or (lambda x: "")

        self.tools = {
            "crm_lookup": CRMLookupTool(),
            "knowledge_base": KnowledgeBaseTool(),
            "payment_api": PaymentTool(),
            "ticket_system": TicketTool(),
        }

    def handle_message(self, context: ConversationContext,
                       customer_message: str) -> str:
        """Process a customer message and return the agent's response."""

        # 1. Record message
        context.add_message("customer", customer_message)

        # 2. Analyze sentiment
        context.sentiment = self.sentiment.analyze(customer_message)

        # 3. Classify intent
        intent_name, confidence = self.classifier.classify(customer_message, context)
        context.current_intent = intent_name

        # 4. Check escalation
        should_esc, esc_reason = self.escalation.should_escalate(context)
        if should_esc:
            context.state = ConversationState.ESCALATED
            context.escalation_reason = esc_reason
            context.add_message("agent", f"[ESCALATED: {esc_reason}]")
            return self.responder.generate(context, "escalation")

        # 5. Execute tool if needed
        tool_result = None
        intent_obj = self.classifier.INTENTS.get(intent_name)
        if intent_obj and intent_obj.requires_tool:
            tool = self.tools.get(intent_obj.tool_name)
            if tool:
                tool_result = self._execute_tool(tool, intent_name, context)
                context.tools_called.append(intent_obj.tool_name)

        # 6. Generate response
        response = self.responder.generate(context, intent_name, tool_result)
        context.add_message("agent", response)

        return response

    def _execute_tool(self, tool: Any, intent: str,
                      context: ConversationContext) -> Any:
        """Execute a tool with appropriate arguments."""
        if isinstance(tool, CRMLookupTool):
            return tool.execute(context.customer_id)
        if isinstance(tool, KnowledgeBaseTool):
            last_msg = context.messages[-1].content if context.messages else ""
            return tool.execute(last_msg)
        if isinstance(tool, TicketTool):
            return tool.execute(
                context.customer_id,
                subject=f"Support: {intent}",
                priority="high" if context.sentiment == Sentiment.ANGRY else "normal",
            )
        return None


# ---------------------------------------------------------------------------
# Demo conversation
# ---------------------------------------------------------------------------

def main() -> None:
    agent = CustomerSupportAgent()
    ctx = ConversationContext(
        conversation_id="conv-001",
        customer_id="C123",
        customer_name="Alex",
    )

    # Simulate conversation
    messages = [
        "I ordered a laptop 3 days ago and haven't received shipping info yet",
        "It's been 3 days and I'm getting frustrated",
        "Can I cancel the order?",
        "Yes please cancel it",
        "Thanks!",
    ]

    print("=" * 60)
    print("CUSTOMER SUPPORT CONVERSATION")
    print("=" * 60)

    for msg in messages:
        print(f"\nCustomer: {msg}")
        response = agent.handle_message(ctx, msg)
        print(f"Agent: {response}")
        print(f"  [Intent: {ctx.current_intent} | Sentiment: {ctx.sentiment.value} | "
              f"State: {ctx.state.value} | Turns: {ctx.turn_count}]")

    print(f"\n{'=' * 60}")
    print(f"Tools used: {ctx.tools_called}")
    print(f"Final state: {ctx.state.value}")


if __name__ == "__main__":
    main()
```

## Key Metrics for Production Systems

| Metric | Target | How Measured |
|--------|--------|-------------|
| **Containment Rate** | >70% | % resolved without human handoff |
| **CSAT Score** | >4.2/5 | Post-conversation survey |
| **First Response Time** | <2s | Time from customer message to agent reply |
| **Resolution Time** | <5 min | Time from start to resolution |
| **Escalation Rate** | <30% | % escalated to human agents |
| **Intent Accuracy** | >90% | Evaluated against labeled test set |

## Common Failure Modes & Mitigations

| Failure | Impact | Mitigation |
|---------|--------|-----------|
| Wrong intent classification | Agent uses wrong tool / gives wrong answer | Confidence threshold + clarification questions |
| Infinite loops | Customer stuck in conversation | Max turns (8-10) + auto-escalation |
| Hallucinated policies | Agent promises things that aren't real | Strict RAG grounding + policy validation |
| PII leakage | Agent repeats customer's private info | PII redaction in both input and output |
| Brand voice violation | Tone mismatch | Response filter + style guide in system prompt |

## Real-World Products

1. **Sierra.ai**: Enterprise AI customer support (by ex-Salesforce CEO)
2. **Intercom Fin**: AI agent built on Intercom's customer platform
3. **Ada**: Enterprise AI customer service platform
4. **Zendesk AI**: AI-powered ticket routing and response
5. **Forethought**: AI for customer support automation
6. **Decagon**: AI agents for enterprise support

---

## 中文摘要

**AI 客户支持智能体**是 2025-2026 年部署最广泛的 AI Agent 系统，每天处理数百万客户交互。Intercom、Zendesk、Sierra、Ada 等公司都已推出生产级产品。

核心架构组件：
1. **意图分类器**：将客户消息分类为订单查询、产品问题、退款、技术支持等 7+ 种意图
2. **情感分析**：实时监控客户情绪（积极/中性/沮丧/愤怒），情绪恶化时自动升级
3. **工具路由器**：根据意图路由到 CRM 查询、知识库 RAG、支付 API、工单系统等
4. **升级管理器**：定义 6 种自动升级触发条件（愤怒、多次失败、明确请求等）
5. **响应生成器**：品牌调性（友好、专业、有同理心）一致的回复

关键指标：**拦截率** >70%（无需人工）、**CSAT** >4.2/5、**首次响应** <2s、**升级率** <30%。

最危险的失败模式：幻觉政策（承诺不存在的政策）、PII 泄露、无限循环、品牌调性不符。每个都需要专门的防护措施。

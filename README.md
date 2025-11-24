# Kafka Order Processing System - Demo Script

## Video Duration: 8-10 minutes

---

## 1. INTRODUCTION (1 minute)

**[Show Title Slide or Desktop]**

"Hello! Today I'll demonstrate a real-time order processing system built with Apache Kafka. This system implements:
- Avro serialization for efficient data transmission
- Real-time price aggregation with running averages
- Retry logic with exponential backoff for handling failures
- A Dead Letter Queue for permanently failed messages

Let's dive into the architecture and see it in action."

---

## 2. ARCHITECTURE OVERVIEW (1 minute)

**[Open: README.md or draw architecture diagram]**

"The system consists of three main components:

**Infrastructure Layer:**
- Kafka Broker - Message broker running on port 9092
- Zookeeper - Coordinates the Kafka cluster
- Schema Registry - Manages Avro schemas on port 8081

**Application Layer:**
- Producer - Generates random order messages
- Consumer - Processes orders with retry logic
- Dead Letter Queue - Captures failed messages

**Data Flow:**
Producer creates orders → Kafka topic (3 partitions) → Consumer processes → Failed messages go to DLQ

**Key Architecture Decisions:**

**Why Avro?** JSON sends field names every message. Avro stores schema once, sends only values. Result: 40% smaller, type-safe, faster.

**Why DLQ?** Failed messages saved for investigation and reprocessing. Without it: data loss. With it: zero data loss.

**Why 3 Partitions?** Like 3 cashiers vs 1 = 3x faster processing. Balance between parallelism and overhead."

---

## 3. SHOW THE CODE STRUCTURE (1 minute)

**[Open VS Code, show file explorer]**

"Let me show you the project structure:

- `docker-compose.yml` - Kafka infrastructure setup
- `schemas/order.avsc` - Avro schema definition for orders
- `producer.py` - Generates random order messages
- `consumer.py` - Processes messages with retry and aggregation
- `view_messages.py` - Utility to view messages from topics
- `requirements.txt` - Python dependencies"

**[Open order.avsc]**

"Our Avro schema defines: orderId (string), product (string), price (float).

Avro vs JSON: For 1 million messages, JSON = 78 MB, Avro = 35 MB. That's 43 MB saved plus type validation."

---

## 4. START THE INFRASTRUCTURE (1 minute)

**[Open Terminal 1]**

"First, let's start the Kafka infrastructure using Docker Compose:"

```bash
cd kafka-order-system
docker-compose up -d
```

**[Wait for containers to start]**

```bash
docker-compose ps
```

"All three services are running:
- Zookeeper on port 2181
- Kafka on port 9092
- Schema Registry on port 8081"

**[Verify topics exist]**

```bash
docker exec -it kafka kafka-topics --list --bootstrap-server localhost:9092
```

"We have two topics:
- `orders-topic` - Main order messages with 3 partitions
- `orders-dlq` - Dead Letter Queue for failed messages"

---

## 5. REGISTER AVRO SCHEMA (30 seconds)

**[Same terminal]**

"Now let's register our Avro schema with Schema Registry:"

```bash
python register_schema.py
```

"Schema successfully registered with ID 1. This allows producers and consumers to serialize and deserialize messages using the same schema."

---

## 6. START THE CONSUMER (1 minute)

**[Open Terminal 2 - Split screen or new window]**

"Let's start the consumer first, so it's ready to process messages:"

```bash
python consumer.py
```

**[Show output]**

"The consumer is now:
- Connected to Kafka on localhost:9092
- Part of the 'order-processors' consumer group
- Listening to the orders-topic
- Ready to send failed messages to DLQ

Notice it's waiting for messages."

---

## 7. START THE PRODUCER (2 minutes)

**[Open Terminal 3 - Another split or window]**

"Now let's start producing messages:"

```bash
python producer.py
```

**[Show producer output]**

"The producer is:
- Generating 50 random order messages
- Using products from our catalog
- Prices ranging from $9.99 to $1,999.99
- Sending one message per second

Watch the delivery confirmations showing:
- Topic name
- Partition assignment (0, 1, or 2)
- Offset in the partition"

**[Switch to Terminal 2 - Consumer]**

"Now look at the consumer terminal! It's processing messages in real-time.

**Key features to highlight:**

1. **Real-time Aggregation:**
   - Running average updates with each message
   - Tracks min and max prices
   - Counts total orders processed

2. **Retry Logic:**
   [Point to a failed message]
   - Processing failed initially
   - Automatic retry with exponential backoff: 2s, 4s, 8s
   - Gives failing services time to recover
   - After 3 retries → DLQ

3. **Successful Processing:**
   Most messages process successfully on the first attempt
   Running average is calculated in real-time"

**[Let it run until producer finishes]**

---

## 8. VIEW MESSAGES FROM TOPICS (1.5 minutes)

**[Open Terminal 4 or use Terminal 3 after producer finishes]**

"Let's verify the messages in Kafka using our viewer utility.

**View main topic messages:**"

```bash
python view_messages.py orders-topic 5
```

"Here we see the first 5 messages:
- Order IDs, products, and prices
- Partition and offset information
- All properly serialized with Avro"

**[View DLQ messages]**

```bash
python view_messages.py orders-dlq
```

"Failed messages after 3 retry attempts. Without DLQ: data loss. With DLQ: saved, investigated, reprocessed. Zero data loss guarantee."

---

## 9. CHECK CONSUMER GROUP STATUS (30 seconds)

**[Same terminal]**

"Let's check the consumer group status:"

```bash
docker exec -it kafka kafka-consumer-groups --bootstrap-server localhost:9092 --describe --group order-processors
```

"This shows:
- Current offset - messages consumed
- Log end offset - total messages
- Lag - messages pending (should be 0)

Our consumer has processed all messages with no lag!"

---

## 10. SHOW FINAL STATISTICS (30 seconds)

**[Go back to Consumer terminal - Terminal 2]**

**[Press Ctrl+C to stop consumer]**

"When we stop the consumer gracefully, it shows final statistics:
- Total orders processed
- Average price
- Min and max prices
- Total revenue

This demonstrates the real-time aggregation capability."

---

## 11. DEMONSTRATE PARTITION DISTRIBUTION (1 minute)

**[Terminal]**

"Message distribution across partitions:"

```bash
docker exec -it kafka kafka-run-class kafka.tools.GetOffsetShell --broker-list localhost:9092 --topic orders-topic
```

"3 partitions = 3x parallel processing. Too few (1) = bottleneck. Too many (100) = overhead. 3 is balanced for this demo, scalable in production."

---

## 12. CONCLUSION (1 minute)

**[Show full desktop or README]**

"In this demo, we've seen:

✅ **Kafka Infrastructure** - Zookeeper, Broker, Schema Registry
✅ **Avro Serialization** - Type-safe, efficient message format
✅ **Producer** - Generating and sending messages
✅ **Consumer** - Processing with retry logic
✅ **Real-time Aggregation** - Running average calculation
✅ **Retry Mechanism** - Exponential backoff (2s, 4s, 8s)
✅ **Dead Letter Queue** - Capturing failed messages
✅ **Partition Distribution** - Parallel processing capability

**Real-world applications:**
- E-commerce order processing
- Payment transaction handling
- IoT sensor data processing
- Log aggregation systems

The complete source code is available on GitHub at [your-repo-url].

Thank you for watching!"

---

## CLEANUP (Optional - if showing in video)

```bash
# Stop containers
docker-compose down

# Clean up (optional)
docker system prune -f
```

---

## TIPS FOR RECORDING:

### Before Recording:
1. ✅ Close unnecessary applications
2. ✅ Clear terminal history
3. ✅ Set terminal font size large (16pt+)
4. ✅ Test all commands beforehand
5. ✅ Reset Kafka (clean state): `docker-compose down -v` then `docker-compose up -d`
6. ✅ Have 3-4 terminal windows ready
7. ✅ Test screen recording software

### During Recording:
1. 🎤 Speak clearly and at moderate pace
2. 🖱️ Move mouse slowly when pointing
3. ⏸️ Pause briefly between sections
4. 📺 Keep terminals visible (split screen)
5. 🔍 Zoom in on important output
6. ⏱️ Don't rush - let processes complete

### Video Layout Suggestions:
```
┌─────────────────┬─────────────────┐
│  Terminal 1     │   Terminal 2    │
│  (Commands)     │   (Consumer)    │
├─────────────────┼─────────────────┤
│  Terminal 3     │   VS Code       │
│  (Producer)     │   (Code view)   │
└─────────────────┴─────────────────┘
```

### Screen Recording Tools:
- **Windows**: OBS Studio (free), ShareX, Camtasia
- **Screen resolution**: 1920x1080 (Full HD)
- **Frame rate**: 30 FPS minimum
- **Audio**: Record system audio + microphone

---

## ALTERNATIVE: SHORTER 5-MINUTE VERSION

If you need a shorter demo:

1. **Introduction** (30s) - Brief overview
2. **Architecture** (30s) - Quick diagram
3. **Start Services** (1min) - Docker + Schema
4. **Run Producer & Consumer** (2min) - Show in action
5. **View Results** (1min) - Messages and statistics
6. **Conclusion** (30s) - Summary

---

## TROUBLESHOOTING DURING DEMO:

**If Kafka doesn't start:**
```bash
docker-compose down -v
docker-compose up -d
# Wait 30 seconds
```

**If consumer shows no messages:**
```bash
# Check consumer group
docker exec -it kafka kafka-consumer-groups --list --bootstrap-server localhost:9092
# Reset offset if needed
```

**If schema registration fails:**
```bash
# Check Schema Registry
curl http://localhost:8081/subjects
# Re-register
python register_schema.py
```

---

## POST-PRODUCTION EDITING:

1. Add title screen with:
   - Assignment name
   - Your name and student ID
   - Date

2. Add text overlays for:
   - Key concepts
   - Component names
   - Important numbers (partitions, retries)

3. Speed up slow parts:
   - Container startup
   - Schema registration
   - Waiting periods

4. Add background music (optional, low volume)

5. Export settings:
   - Format: MP4 (H.264)
   - Resolution: 1920x1080
   - Bitrate: 5000-8000 kbps

---

## SUBMISSION CHECKLIST:

- [ ] Video file (MP4, 8-10 minutes)
- [ ] GitHub repository link in video description
- [ ] README.md with setup instructions
- [ ] All code files included
- [ ] Video shows your name/ID at start
- [ ] Audio is clear and audible
- [ ] All features demonstrated
- [ ] Error handling shown (retry logic)
- [ ] Final statistics displayed

Good luck with your demo! 🚀

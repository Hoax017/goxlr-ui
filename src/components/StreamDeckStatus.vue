<template>
  <div v-if="isSupported()" class="streamDeckStatus" role="status">
    <span v-if="getConnection() === 'Connected'" class="connected">
      {{ $t('message.streamDeck.connected') }}
    </span>
    <span v-else-if="getConnection() === 'Connecting'" class="connecting">
      {{ $t('message.streamDeck.connecting') }}
    </span>
    <button v-else class="notConnected" :title="getClickTitle()" :aria-label="getClickTitle()" @click="onClick">
      {{ $t('message.streamDeck.notConnected') }}
    </button>
  </div>
</template>

<script>
import {store} from "@/store";
import {websocket} from "@/util/sockets";

export default {
  name: "StreamDeckStatus",

  methods: {
    getStreamDeck() {
      if (!store.isConnected() || store.getConfig() === undefined || store.getConfig() === null) {
        return undefined;
      }
      return store.getConfig().stream_deck;
    },

    isSupported() {
      // Older daemons don't report a Stream Deck status
      const streamDeck = this.getStreamDeck();
      return streamDeck !== undefined && streamDeck !== null && streamDeck.connection !== undefined;
    },

    getConnection() {
      return this.getStreamDeck().connection;
    },

    getClickTitle() {
      if (this.getStreamDeck().enabled) {
        return this.$t('message.streamDeck.retryTitle');
      }
      return this.$t('message.streamDeck.enableTitle');
    },

    onClick() {
      if (!this.getStreamDeck().enabled) {
        websocket.send_daemon_command({"SetStreamDeckEnabled": true});
        return;
      }
      websocket.send_daemon_command("StreamDeckReconnect");
    },
  },
}
</script>

<style scoped>
.streamDeckStatus {
  position: absolute;
  right: 8px;
  top: 0;
  padding: 3px;
  font-family: sans-serif;
  color: #444444;
}

.connected {
  color: #59b1b6;
}

.notConnected {
  font: inherit;
  color: #b06060;
  background: none;
  border: none;
  padding: 0;
  cursor: pointer;
  text-decoration: underline;
}

.notConnected:hover {
  color: #ff7070;
}
</style>

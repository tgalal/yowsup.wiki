# Signal (Protocol) (= Axolotl, previously) in yowsup

Yowsup now implements end-to-end encryption protocol found in [Textsecure](https://github.com/WhisperSystems/TextSecure/), which WhatsApp has [recently adapted](https://whispersystems.org/blog/whatsapp/) in their Android clients, and slowly coming to other platforms. This was achieved by porting [libsignal-protocol-java](https://github.com/WhisperSystems/libaxolotl-android) library to python ([python-axolotl](https://github.com/tgalal/python-axolotl)) and integrating it with yowsup.

## How it works in yowsup

Because of the [layer-architecture](https://github.com/tgalal/yowsup/wiki/Yowsup-2.0-Architecture) in yowsup, it was easy to just snap in a new axolotl layer, without any of the other layers knowing/caring about the existence of this feature. 

Remark(added 2016-09-xx): Please note that by now, the Axolotl Layer becomes Axolotl Layer**s**.
(Ref: ["Split up axolotl into 3 layers"](https://github.com/tgalal/yowsup/commit/8cb3a84dc100ad7d688650d3db9e7ebafaddc3a7))


![axolotl_layer_placement](http://s21.postimg.org/mqmrj5z5j/axolotl_layer.png)

The layer intercepts incoming and outgoing messages, and handles the following:

- Generating prekeys, signed prekey, identity key, registration id, persisting and sending them to WhatsApp if they don't exist
- Automatically regenerating and sending new keys when we get a notification from WhatsApp to do so
- Establishing sessions and fetching prekeybundle for a recipient with no session when you send a message to them.
- Transforming outgoing message data from upper layers into encrypted prewhispermessages/ whispermessages before sending them, depending on current session state.
- Transforming the incoming encrypted prewhispermessages/whispermessages into plaintext for upper layers to handle normally.
- Acting as a pass-through layer for recipients who don't support encryption yet.

### Notes:

- Session data is stored in '.yowsup/YOUR_PHONE/axolotl.db' found in your user directory.
- To completely disable E2E encryption, just don't add axolotl-layer to your stack
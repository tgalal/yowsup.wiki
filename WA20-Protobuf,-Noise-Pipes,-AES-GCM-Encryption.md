WA20 Payload Protobuf

message ClientPayload {
	
	enum ClientFeature {
		NONE = 0;
	}
	
	required int64 username = 1;
	optional bytes legacyPassword = 2;
	required bool passive = 3;
	repeated ClientFeature clientFeatures = 4;
	required UserAgent userAgent = 5;
	optional WebInfo webInfo = 6;
	required string pushName = 7;
	
	message UserAgent {
		enum ReleaseChannel {
			RELEASE=0;
			BETA=1;
			ALPHA=2;
			DEBUG=3;
		}
		
		enum Platform {
			ANDROID=0;
			IOS=1;
			WINDOWS_PHONE=2;
			BLACKBERRY=3;
			BLACKBERRYX=4;
			S40=5;
			S60=6;
			PYTHON_CLIENT=7;
			TIZEN=8;
		}
		
		message AppVersion {
			required int32 primary = 1;
			required int32 secondary = 2;
			required int32 tertiary = 3;
			optional int32 quaternary = 4;
		}
		
		optional Platform platform = 1 \[default = ANDROID\];
		required AppVersion appVersion = 2;
		required string mcc = 3;
		required string mnc = 4;
		required string osVersion = 5;
		required string manufacturer = 6;
		required string device = 7;
		required string osBuildNumber = 8;
		required string phoneId = 9;
		optional ReleaseChannel releaseChannel = 10 \[default = RELEASE\];
		required string localeLanguageIso6391_ = 11;
		required string localeCountryIso31661Alpha2 = 12;
		
	}
	
	message WebInfo {
		optional string refToken = 1;
		optional string version = 2;
		optional WebdPayload webdPayload = 3;
		
		message WebdPayload {
			optional bool usesParticipantInKey = 1;
			optional bool supportsStarredMessages = 2;
			optional bool supportsDocumentMessages = 3;
			optional bool supportsUrlMessages = 4;
			optional bool supportsMediaRetry = 5;
			optional bool supportsE2EImage = 6;
			optional bool supportsE2EVideo = 7;
			optional bool supportsE2EAudio = 8;
			optional bool supportsE2EDocument = 9;
		}
	}
	
}

message HandshakeMessage {
	message ClientHello {
		optional bytes ephemeral = 1;
		optional bytes static = 2;
		optional bytes payload = 3;
	}
	
	message ServerHello {
		optional bytes ephemeral = 1;
		optional bytes static = 2;
		optional bytes payload = 3;
	}
	
	message ClientFinish {
		optional bytes static = 1;
		optional bytes payload = 2;
	}
	
	optional ClientHello clientHello = 2;
	optional ServerHello serverHello = 3;
	optional ClientFinish clientFinish = 4;
	
}

message NoiseCertificate {
	required bytes details = 1;
	required bytes signature = 2;
	
	message Details {
		required int32 serial = 1;
		required string issuer = 2;
		required int64 expires = 3;
		required string subject = 4;
		required bytes key = 5;
	}
	
}
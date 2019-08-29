```KAFKA SETUP FOR RUNNING THE DEMO PROJECT SPRING-KAFKA```

```
1.Download Kafka
2.tar -xzf kafka_2.11-1.1.0.tgz
3.cd kafka_2.11-1.1.0
4.Run Zookeeper
  bin/zookeeper-server-start.sh config/zookeeper.properties
5.Run Kafka Broker
  bin/kafka-server-start.sh config/server.properties
6.Create Topic test
  bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test
7.Create Topic user
  bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic user
8.Create Producer to produce message to above topic test
  bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test
9.Create Consumer to consume message from above topic test
  bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning
  
  ```


## Kafka Setup for two way SSL

```

Kafka Set up
* Download Kafka and untar it: 
       https://archive.apache.org/dist/kafka/1.0.1/kafka_2.11-1.0.1.tgz
       tar -xzf kafka_2.11-1.0.1.tgz
       cd kafka_2.11-1.0.1

* SSL Set up:

   * Generate Keystores: Set up the ssl for kafka brokers by execute the [script](https://github.com/gopalkrushnapattanaik/Coding/blob/master/kafka-generate-ssl.sh)
    The Script will enquire multiples inputs. Remember the password provided and possibly use the same password 
   everywhere. 
   * Configure brokers:
      * Switch to the directory where kafka is installed
      * Open the config/server.properties file and do the following changes of the property:
          

            listeners=SSL://localhost:9092
            advertised.listeners=SSL://localhost:9092
            security.inter.broker.protocol = SSL #newly added property
            port=9092
            advertised.host.name=localhost
            ssl.keystore.location=<keyStoreLocation>
            ssl.keystore.password==<password>
            ssl.key.password=<password>
            ssl.truststore.location=<trustStoreLocation>
            ssl.truststore.password=<password>

     * Add additional field in both server.properties and client-ssl.poperties if you are using kafka version 2.12+
             
                 ssl.endpoint.identification.algorithm=

     * Create a new file under config as:
        
         * vi config/client-ssl.poperties
         * Add the below contents to it and save the file


               bootstrap.servers=localhost:9092 
               security.protocol=SSL
               ssl.truststore.location=<trustStoreLocation>
               ssl.truststore.password=<password>
               ssl.keystore.location=<keyStoreLocation>
               ssl.keystore.password=<password>
               ssl.key.password=<password>

     * Start the ZooKeeper :

              bin/zookeeper-server-start.sh config/zookeeper.properties
     * Start the KafkaKeeper:

	         bin/kafka-server-start.sh config/server.properties

     * Test The Scenario:
         * Create a topic :
              
                bin/kafka-topics.sh --create --zookeeper localhost:2181 -replication-factor 1 --partitions 13 --topic my-topic
         * Execute producer in console:

                bin/kafka-console-producer.sh --broker-list ssl://localhost:9092 --topic my-topic --producer.config config/client-ssl.poperties
         * Execute Consumer in a new console:

                bin/kafka-console-consumer.sh --bootstrap-server ssl://localhost:9092 --topic       my-topic --consumer.config config/client-ssl.poperties --from-beginning

        Check by providing some inputs in producer and check is that getting consumed in consumer console. 


           * Environment Variables :
 
         
            PARAMSPEC=<PARAMSPEC>;
            FILESECRETKEY=<FILESECRETKEY>;
            CREDENTIALS=<encryptFileLocation>;
            sslTrustStoreLocation=<truststoreLocation>;
            sslKeyStoreLocation=<keystoreLocation>
  
            **Keys will be provided in person


  * Generate encrypt file
     * Get a copy of encrypt.dat file, which will contains encrypted data for server credentials, decrypt it and change 
the password you used for kafka setup. To decrypt and encrypt use the below steps:
         * Search the program in the project ‘FileEncryptDecryptUtil’ and change the mode from ENCRYPT_MODE to DECRYPT_MODE and execute
  
    !
       * The program will ask for the inputs like
             
                  file_path = <filePathLocation>
	          16DigitChar = <16DigitChar>
                  16DigitChar = <16DigitChar>

         * Open the decrypted file change the password and encrypt it using the same program, but now again change the mode from DECRYPT_MODE to ENCRYPT_MODE. Once generated copy the file into the project root directory

     * Execute the application

```


```

import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.security.InvalidAlgorithmParameterException;
import java.security.InvalidKeyException;
import java.security.NoSuchAlgorithmException;
import java.security.spec.AlgorithmParameterSpec;
import java.util.Scanner;

import javax.crypto.Cipher;
import javax.crypto.CipherOutputStream;
import javax.crypto.NoSuchPaddingException;
import javax.crypto.SecretKey;
import javax.crypto.spec.IvParameterSpec;
import javax.crypto.spec.SecretKeySpec;

public class FileEncryptDecryptUtil {

	public static void main(String[] args) {

		Scanner scanner = new Scanner(System.in);
		System.out.println("Enter the file to encrypt");
		String fileLoc = scanner.nextLine();
		System.out.println("Enter the 16 char length alpha characters for secret key");
		String key = scanner.nextLine();
		System.out.println(
				"Enter the 16 char length alpha characters for param spec (this can be same as secret key or different)");
		String paramSpec = scanner.nextLine();
		File encrpytFile = new File("encrypt.dat");
		if (null != fileLoc && null != key && null != paramSpec) {
			try {
				SecretKey secretKey = new SecretKeySpec(key.getBytes(), "AES");
				AlgorithmParameterSpec algoParamSpec = new IvParameterSpec(paramSpec.getBytes());
				Cipher cipher = Cipher.getInstance("AES/CBC/PKCS5Padding");
				cipher.init(Cipher.ENCRYPT_MODE, secretKey, algoParamSpec);
				OutputStream os = new FileOutputStream(new File("encrypt.dat"));
				byte[] buf = new byte[1024];
				InputStream is = new FileInputStream(new File(fileLoc));
				os = new CipherOutputStream(os, cipher);
				// read in the clear text and write to out to encrypt
				int numRead = 0;
				while ((numRead = is.read(buf)) >= 0) {
					os.write(buf, 0, numRead);
				}
				is.close();
				os.close();
			} catch (FileNotFoundException e) {
				e.printStackTrace();
			} catch (NoSuchAlgorithmException e) {
				e.printStackTrace();
			} catch (NoSuchPaddingException e) {
				e.printStackTrace();
			} catch (InvalidKeyException e) {
				e.printStackTrace();
			} catch (InvalidAlgorithmParameterException e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			} catch (IOException e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			}
		}
		scanner.close();
		System.out.println("Encrypted file location : "+ encrpytFile.getAbsolutePath());
	}
	
}

```

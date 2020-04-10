## pom.xml dependencies
```xml
<dependency>
  <groupId>com.qcloud</groupId>
  <artifactId>cos_api</artifactId>
  <version>5.6.19</version>
</dependency>
<dependency>
  <groupId>com.tencent.cloud</groupId>
  <artifactId>cos-sts-java</artifactId>
  <version>3.0.6</version>
</dependency>
```
## CosTest.java
```java
import java.util.List;
import java.util.TreeMap;

import org.json.JSONObject;

import com.qcloud.cos.COSClient;
import com.qcloud.cos.ClientConfig;
import com.qcloud.cos.auth.BasicCOSCredentials;
import com.qcloud.cos.model.COSObjectSummary;
import com.qcloud.cos.model.ListObjectsRequest;
import com.qcloud.cos.model.ObjectListing;
import com.qcloud.cos.region.Region;
import com.tencent.cloud.CosStsClient;

public class CosTest {
	private static final String secretId = "********************************";
	private static final String secretKey = "********************************";
	private static final String bucket = "test-1301758919";
	private static final String region = "ap-guangzhou";
	private static COSClient cos;
	
	private static COSClient initClient() {
		if (cos != null) {
			cos.shutdown();
		}
		BasicCOSCredentials cred = new BasicCOSCredentials(secretId, secretKey);
		ClientConfig clientConfig = new ClientConfig(new Region(region));
		return cos = new COSClient(cred, clientConfig);
	}
	
	private static void shutdownClient() {
		if (cos != null) {
			cos.shutdown();
		}
		cos = null;
	}
	
	public static List<COSObjectSummary> listObjects(String prefix, Integer max) {
		ListObjectsRequest listObjectsRequest = new ListObjectsRequest();
		listObjectsRequest.setBucketName(bucket);
		listObjectsRequest.setPrefix(prefix);
		listObjectsRequest.setMaxKeys(1000);
		ObjectListing objectListing = null;
		try {
			cos = initClient();
			objectListing = cos.listObjects(listObjectsRequest);
			List<COSObjectSummary> list = objectListing.getObjectSummaries();
			return list;
		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			shutdownClient();
		}
		return null;
	}	
	
	public static JSONObject getCredential(String prefix) {
		TreeMap<String, Object> map = new TreeMap<String, Object>();

		try {
			map.put("SecretId", secretId);
			map.put("SecretKey", secretKey);
			map.put("durationSeconds", 1800);
			map.put("bucket", bucket);
			map.put("region", region);
			map.put("allowPrefix", prefix);
			String[] allowActions = new String[] {
					"name/cos:PutObject",// 简单上传
					"name/cos:PostObject",// 表单上传
				};
			map.put("allowActions", allowActions);

			JSONObject credential = CosStsClient.getCredential(map);
			return credential;
		} catch (Exception e) {
			e.printStackTrace();
		}
		return null;
	}
	
	public static void main(String[] args) {
		//list objects success
		List<COSObjectSummary> objects = listObjects("", 10);
		if (objects != null) {
			for (COSObjectSummary obj : objects) {
				System.out.println(obj.getKey());
			}
		}
		
		//getCredential result = {"code":-2700,"location":"com.qcloud.Common.Request:225","message":"api sdk throw exception! java.net.SocketTimeoutException: connect timed out"}
		JSONObject credential = getCredential("*");
		System.out.println(credential);
	}
}
```
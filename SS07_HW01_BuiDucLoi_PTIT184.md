# Bài 1: Phân tích & Lựa chọn prompt viết hàm/code snippet

## Đáp án lựa chọn: B

Phương án B là tối ưu nhất vì nó có cấu trúc rõ ràng theo 4 phần kỹ thuật:

- Input: mô tả chính xác đầu vào là chuỗi XML chứa các giao dịch.
- Processing: nêu rõ cách xử lý, kiểm duyệt dữ liệu biên và bắt lỗi XML.
- Output: chỉ định rõ đầu ra là List<TransactionDTO>.
- Language: quy định ngôn ngữ Java 17 và kiểu dữ liệu cụ thể.

Ngoài ra, prompt B còn áp dụng kỹ thuật Dry-run CoT: buộc AI phải

1. phác thảo thuật toán trước,
2. chạy thử bằng ca dữ liệu lỗi (thiếu thẻ đóng),
3. mới sinh mã hoàn chỉnh.

Điều này giúp giảm nguy cơ AI viết code thiếu kiểm tra lỗi hoặc suy luận sai logic.

## Vì sao loại trừ các phương án còn lại

### Phương án A

- Quá mơ hồ: không nêu rõ cấu trúc XML, kiểu đầu ra, điều kiện kiểm duyệt dữ liệu.
- Không yêu cầu xử lý lỗi XML một cách có hệ thống.
- AI có thể sinh ra code thiếu kiểm tra hoặc dùng logic quá chung.

### Phương án C

- Sai trọng tâm: yêu cầu dùng Stream API song song và Spring XML Reader, nhưng đề bài chỉ cần một hàm Java 17 đơn giản, dùng thư viện tích hợp sẵn.
- Có nguy cơ AI sinh code quá phức tạp, không phù hợp với yêu cầu và dễ bị lỗi logic.
- Còn có nguy cơ “bỏ qua lỗi” và lưu thẳng vào database, điều này không nằm trong yêu cầu.

## Mã nguồn Java hoàn chỉnh

```java
import java.io.IOException;
import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;

import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.NodeList;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;

public class TransactionParser {

    public static List<TransactionDTO> parseTransactions(String xml) throws InvalidTransactionException {
        if (xml == null || xml.isBlank()) {
            throw new InvalidTransactionException("XML input is empty");
        }

        try {
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
            factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
            factory.setFeature("http://xml.org/sax/features/external-general-entities", false);
            factory.setFeature("http://xml.org/sax/features/external-parameter-entities", false);
            factory.setXIncludeAware(false);
            factory.setExpandEntityReferences(false);

            DocumentBuilder builder = factory.newDocumentBuilder();
            Document document = builder.parse(new InputSource(new StringReader(xml)));

            List<TransactionDTO> transactions = new ArrayList<>();
            NodeList nodes = document.getElementsByTagName("transaction");

            for (int i = 0; i < nodes.getLength(); i++) {
                Element element = (Element) nodes.item(i);

                String id = getTextContent(element, "id");
                String amountText = getTextContent(element, "amount");
                String status = getTextContent(element, "status");

                if (id == null || id.isBlank()) {
                    throw new InvalidTransactionException("Transaction id cannot be null or empty");
                }

                double amount;
                try {
                    amount = Double.parseDouble(amountText);
                } catch (NumberFormatException ex) {
                    throw new InvalidTransactionException("Invalid amount for transaction id: " + id, ex);
                }

                if (amount <= 0) {
                    throw new InvalidTransactionException("Amount must be greater than 0 for transaction id: " + id);
                }

                transactions.add(new TransactionDTO(id.trim(), amount, status == null ? "" : status.trim()));
            }

            return transactions;
        } catch (ParserConfigurationException | SAXException | IOException e) {
            throw new InvalidTransactionException("Invalid XML format", e);
        }
    }

    private static String getTextContent(Element parent, String tagName) {
        NodeList list = parent.getElementsByTagName(tagName);
        if (list.getLength() == 0) {
            return null;
        }
        return list.item(0).getTextContent().trim();
    }
}

class TransactionDTO {
    private final String id;
    private final double amount;
    private final String status;

    public TransactionDTO(String id, double amount, String status) {
        this.id = id;
        this.amount = amount;
        this.status = status;
    }

    public String getId() {
        return id;
    }

    public double getAmount() {
        return amount;
    }

    public String getStatus() {
        return status;
    }
}

class InvalidTransactionException extends Exception {
    public InvalidTransactionException(String message) {
        super(message);
    }

    public InvalidTransactionException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

# Tutorial: Using Multimodal inputs with GPT4o for Image Recognition on SAP AI Core

*In this tutorial we are going to learn on how to consume GPT4o LLM on AI core deployed on SAP AI core.*

> [!TIP]
> **🧪 Do it hands-on in MyBTP**
> - [Using Multimodal inputs with GPT4o for Image Recognition on SAP AI Core](https://kiaanwankhede.github.io/MyBTP/#/practice/item/ai-core-gpt4o-consumption): this SAP tutorial as a guided practice, with a check at each step
> - MyBTP is a clickable imitation of the SAP screens: the data, models and SDKs are stand-ins, so results differ from a real SAP AI Core.

<!-- Postman and curl parts removed on purpose (9 Dec 2026, at Hitesh's request). When a later pass re-reads SAP's GPT-4o tutorial, do not add them back. -->

> **How this chapter is laid out:** one part, 14.1 Python: generative AI hub SDK, with five examples in order: scene detection, object detection, graph analysis, math, and image to text. The tutorial's Postman and curl parts are left out at your request.

## You will learn

- How to inference GPT4o with multimodal inputs on AI core

## Prerequisites

- A BTP global account
If you are an SAP Developer or SAP employee, please refer to the following links ( **for internal SAP stakeholders only** ) - 
[How to create a BTP Account (internal)](https://me.sap.com/notes/3493139)
[SAP AI Core](https://help.sap.com/docs/sap-ai-core?version=INTERNAL&locale=en-US&state=PRODUCTION)
If you are an external developer or a customer or a partner kindly refer to this [tutorial](https://developers.sap.com/tutorials/btp-cockpit-entitlements.html)
- Ai core setup and basic knowledge: [Link to documentation](https://developers.sap.com/tutorials/ai-core-setup.html)
- Ai core Instance with Standard Plan or Extended Plan

Multimodality refers to the ability of a model to process and interpret different types of inputs, such as text, images, audio, or video. In the context of GPT-4o on SAP AI Core, multimodal input allows the model to understand and generate responses that incorporate both text and visual data. This enhances the model's ability to perform complex tasks, such as scene detection, object recognition, and image analysis, by combining the strengths of both language processing and image recognition.
In this tutorial, we will demonstrate these capabilities with the help of GPT-4o, with a sample input and output, which can be replicated in future for various use cases.

---

## 14.1 Python: generative AI hub SDK

> [!NOTE]
> **📍 Corrected: the image is now sent as base64**
> - SAP's code downloads the image and base64-encodes it (`image_base64`), but then sent only the web link (`"url": image_url`). The base64 was never used: the model provider fetched the image from GitHub itself.
> - All five examples below now send the image itself, as a data URL: `data:image/jpeg;base64,…` (`mimetypes` picks `image/jpeg` or `image/png` from the file name).
> - **Why it matters:** a web link works only for public images. Business images (scanned invoices, uploads, anything behind a login) must be sent as base64. The request gets about a third bigger.
> - To send a public link instead, use `"url": image_url` and drop the download.

### 14.1.1 Scene Detection

In this step, we demonstrate how to use GPT-4o to describe a scene depicted in an image. By providing both text and an image URL as input, the model is able to generate a descriptive response that captures the key elements of the scene. This capability is particularly useful for applications like automated content tagging, visual storytelling, or enhancing user experience in multimedia platforms and more.

Follow the further steps to replicate scene detection using GPT-4o.

To utilize the GPT-4o model, which supports both text and image inputs, use the code below. This example demonstrates how to create a prompt with an image URL and a text query, enabling the model to process and provide a response based on both visual and textual information.

Note: You can replace the image URL with any image of your choice and modify the text prompt to ask the model any question about that image based on your specific needs.

```PYTHON
from gen_ai_hub.proxy.native.openai import chat
import requests
import base64
import mimetypes

def encode_image_from_url(image_url):
    """Download and encode image to base64 format from URL."""
    response = requests.get(image_url)
    if response.status_code == 200:
        return base64.b64encode(response.content).decode("utf-8")
    else:
        raise Exception(f"Failed to download image. Status code: {response.status_code}")

def create_image_prompt(image_url, text_prompt):
    """Create a prompt message for the model with the image data."""
    # Encode image URL to base64 format
    image_base64 = encode_image_from_url(image_url)
    
    # Create messages including both text and image input
    messages = [
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": text_prompt
                },
                {
                    "type": "image_url",
                    "image_url": {
                        "url": f"data:{mimetypes.guess_type(image_url)[0]};base64,{image_base64}"  # send the image itself, as base64
                    }
                }
            ]
        }
    ]
    return messages

def get_response_from_model(model_name, messages):
    """Send messages to the model and return the response."""
    kwargs = dict(model_name=model_name, messages=messages)
    response = chat.completions.create(**kwargs)
    return response.to_dict()["choices"][0]["message"]["content"]

# Example usage
image_url = "https://raw.githubusercontent.com/SAP-samples/ai-core-samples/main/09_BusinessAIWeek/images/sceneDetection.jpg"
text_prompt = "Describe the image in one line."  # Prompt asking for the description
model_name = "gpt-4o"  # Replace with the model that supports image input

# Create prompt with image and text
messages = create_image_prompt(image_url, text_prompt)

# Get response from model
response = get_response_from_model(model_name, messages)
print(response)
```
By following this example, you can easily integrate image-based inputs with the GPT-4o model and leverage its ability to understand and generate responses based on both visual and text content. For additional guidance, refer to the screenshot below.
![image](images/ai-core-gpt4o-consumption/img/sceneDetectionSDK.png)

For more information on the models refer to [Hello GPT-4o](https://openai.com/index/hello-gpt-4o/)

### 14.1.2 Object Detection

This step focuses on identifying and labeling objects within an image. The multimodal input allows GPT-4o to analyze the visual data and generate a list of objects detected in the scene. Object detection is crucial for tasks such as inventory management, autonomous driving, and augmented reality applications and such.

Follow the further steps to replicate object detection using GPT-4o.

To utilize the GPT-4o model, which supports both text and image inputs, use the code below. This example demonstrates how to create a prompt with an image URL and a text query, enabling the model to process and provide a response based on both visual and textual information.

Note: You can replace the image URL with any image of your choice and modify the text prompt to ask the model any question about that image based on your specific needs.

```PYTHON
from gen_ai_hub.proxy.native.openai import chat
import requests
import base64
import mimetypes

def encode_image_from_url(image_url):
    """Download and encode image to base64 format from URL."""
    response = requests.get(image_url)
    if response.status_code == 200:
        return base64.b64encode(response.content).decode("utf-8")
    else:
        raise Exception(f"Failed to download image. Status code: {response.status_code}")

def create_image_prompt(image_url, text_prompt):
    """Create a prompt message for the model with the image data."""
    # Encode image URL to base64 format
    image_base64 = encode_image_from_url(image_url)
    
    # Create messages including both text and image input
    messages = [
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": text_prompt
                },
                {
                    "type": "image_url",
                    "image_url": {
                        "url": f"data:{mimetypes.guess_type(image_url)[0]};base64,{image_base64}"  # send the image itself, as base64
                    }
                }
            ]
        }
    ]
    return messages

def get_response_from_model(model_name, messages):
    """Send messages to the model and return the response."""
    kwargs = dict(model_name=model_name, messages=messages)
    response = chat.completions.create(**kwargs)
    return response.to_dict()["choices"][0]["message"]["content"]

# Example usage
image_url = "https://raw.githubusercontent.com/SAP-samples/ai-core-samples/main/09_BusinessAIWeek/images/objectDetection.jpg"
text_prompt = "give me the bottle color and its count."  # Prompt asking for the description
model_name = "gpt-4o"  # Replace with the model that supports image input

# Create prompt with image and text
messages = create_image_prompt(image_url, text_prompt)

# Get response from model
response = get_response_from_model(model_name, messages)
print(response)
```
By following this example, you can easily integrate image-based inputs with the GPT-4o model and leverage its ability to understand and generate responses based on both visual and text content. For additional guidance, refer to the screenshot below.
![image](images/ai-core-gpt4o-consumption/img/objectDetectionSDK.png)

For more information on the models refer to [Hello GPT-4o](https://openai.com/index/hello-gpt-4o/)

### 14.1.3 Graph Analysis

Here, the tutorial demonstrates how GPT-4o can be used to interpret and analyze data presented in graphical form. By combining text and image input, the model can extract meaningful insights from charts, graphs, and other visual data representations. This step is valuable for data analysis, reporting, and decision-making processes.

Follow the further steps to replicate graph analysis using GPT-4o.

To utilize the GPT-4o model, which supports both text and image inputs, use the code below. This example demonstrates how to create a prompt with an image URL and a text query, enabling the model to process and provide a response based on both visual and textual information.

Note: You can replace the image URL with any image of your choice and modify the text prompt to ask the model any question about that image based on your specific needs.

```PYTHON
from gen_ai_hub.proxy.native.openai import chat
import requests
import base64
import mimetypes

def encode_image_from_url(image_url):
    """Download and encode image to base64 format from URL."""
    response = requests.get(image_url)
    if response.status_code == 200:
        return base64.b64encode(response.content).decode("utf-8")
    else:
        raise Exception(f"Failed to download image. Status code: {response.status_code}")

def create_image_prompt(image_url, text_prompt):
    """Create a prompt message for the model with the image data."""
    # Encode image URL to base64 format
    image_base64 = encode_image_from_url(image_url)
    
    # Create messages including both text and image input
    messages = [
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": text_prompt
                },
                {
                    "type": "image_url",
                    "image_url": {
                        "url": f"data:{mimetypes.guess_type(image_url)[0]};base64,{image_base64}"  # send the image itself, as base64
                    }
                }
            ]
        }
    ]
    return messages

def get_response_from_model(model_name, messages):
    """Send messages to the model and return the response."""
    kwargs = dict(model_name=model_name, messages=messages)
    response = chat.completions.create(**kwargs)
    return response.to_dict()["choices"][0]["message"]["content"]

# Example usage
image_url = "https://raw.githubusercontent.com/SAP-samples/ai-core-samples/main/09_BusinessAIWeek/images/graph.jpg"
text_prompt = "what is this graph about"  # Prompt asking for the description
model_name = "gpt-4o"  # Replace with the model that supports image input

# Create prompt with image and text
messages = create_image_prompt(image_url, text_prompt)

# Get response from model
response = get_response_from_model(model_name, messages)
print(response)
```
By following this example, you can easily integrate image-based inputs with the GPT-4o model and leverage its ability to understand and generate responses based on both visual and text content. For additional guidance, refer to the screenshot below.
![image](images/ai-core-gpt4o-consumption/img/graphSDK.png)

For more information on the models refer to [Hello GPT-4o](https://openai.com/index/hello-gpt-4o/)

### 14.1.4 Math

In this step, we explore how GPT-4o handles mathematical problems that involve both textual descriptions and visual data. The model can solve equations, interpret mathematical expressions in images, and provide detailed explanations of its reasoning. This capability is useful in educational tools, scientific research, and engineering applications.

Follow the further steps to replicate mathematical operations using GPT-4o.

To utilize the GPT-4o model, which supports both text and image inputs, use the code below. This example demonstrates how to create a prompt with an image URL and a text query, enabling the model to process and provide a response based on both visual and textual information.

Note: You can replace the image URL with any image of your choice and modify the text prompt to ask the model any question about that image based on your specific needs.

```PYTHON
from gen_ai_hub.proxy.native.openai import chat
import requests
import base64
import mimetypes

def encode_image_from_url(image_url):
    """Download and encode image to base64 format from URL."""
    response = requests.get(image_url)
    if response.status_code == 200:
        return base64.b64encode(response.content).decode("utf-8")
    else:
        raise Exception(f"Failed to download image. Status code: {response.status_code}")

def create_image_prompt(image_url, text_prompt):
    """Create a prompt message for the model with the image data."""
    # Encode image URL to base64 format
    image_base64 = encode_image_from_url(image_url)
    
    # Create messages including both text and image input
    messages = [
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": text_prompt
                },
                {
                    "type": "image_url",
                    "image_url": {
                        "url": f"data:{mimetypes.guess_type(image_url)[0]};base64,{image_base64}"  # send the image itself, as base64
                    }
                }
            ]
        }
    ]
    return messages

def get_response_from_model(model_name, messages):
    """Send messages to the model and return the response."""
    kwargs = dict(model_name=model_name, messages=messages)
    response = chat.completions.create(**kwargs)
    return response.to_dict()["choices"][0]["message"]["content"]

# Example usage
image_url = "https://raw.githubusercontent.com/SAP-samples/ai-core-samples/main/09_BusinessAIWeek/images/math.jpg"
text_prompt = "find x"  # Prompt asking for the description
model_name = "gpt-4o"  # Replace with the model that supports image input

# Create prompt with image and text
messages = create_image_prompt(image_url, text_prompt)

# Get response from model
response = get_response_from_model(model_name, messages)
print(response)
```
By following this example, you can easily integrate image-based inputs with the GPT-4o model and leverage its ability to understand and generate responses based on both visual and text content. For additional guidance, refer to the screenshot below.
![image](images/ai-core-gpt4o-consumption/img/mathSDK.png)

For more information on the models refer to [Hello GPT-4o](https://openai.com/index/hello-gpt-4o/)

### 14.1.5 Image to Text

The final step focuses on converting visual information into text. By providing an image as input, GPT-4o generates a textual description or transcription of the content. This step is particularly beneficial for accessibility tools, content creation, and archiving visual data.

Follow the further steps to replicate Optical Character Recognition (OCR) using GPT-4o.

To utilize the GPT-4o model, which supports both text and image inputs, use the code below. This example demonstrates how to create a prompt with an image URL and a text query, enabling the model to process and provide a response based on both visual and textual information.

Note: You can replace the image URL with any image of your choice and modify the text prompt to ask the model any question about that image based on your specific needs.

```PYTHON
from gen_ai_hub.proxy.native.openai import chat
import requests
import base64
import mimetypes

def encode_image_from_url(image_url):
    """Download and encode image to base64 format from URL."""
    response = requests.get(image_url)
    if response.status_code == 200:
        return base64.b64encode(response.content).decode("utf-8")
    else:
        raise Exception(f"Failed to download image. Status code: {response.status_code}")

def create_image_prompt(image_url, text_prompt):
    """Create a prompt message for the model with the image data."""
    # Encode image URL to base64 format
    image_base64 = encode_image_from_url(image_url)
    
    # Create messages including both text and image input
    messages = [
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": text_prompt
                },
                {
                    "type": "image_url",
                    "image_url": {
                        "url": f"data:{mimetypes.guess_type(image_url)[0]};base64,{image_base64}"  # send the image itself, as base64
                    }
                }
            ]
        }
    ]
    return messages

def get_response_from_model(model_name, messages):
    """Send messages to the model and return the response."""
    kwargs = dict(model_name=model_name, messages=messages)
    response = chat.completions.create(**kwargs)
    return response.to_dict()["choices"][0]["message"]["content"]

# Example usage
image_url = "https://raw.githubusercontent.com/SAP-samples/ai-core-samples/main/09_BusinessAIWeek/images/handwrittenText.png"
text_prompt = "extract text"  # Prompt asking for the description
model_name = "gpt-4o"  # Replace with the model that supports image input

# Create prompt with image and text
messages = create_image_prompt(image_url, text_prompt)

# Get response from model
response = get_response_from_model(model_name, messages)
print(response)
```
By following this example, you can easily integrate image-based inputs with the GPT-4o model and leverage its ability to understand and generate responses based on both visual and text content. For additional guidance, refer to the screenshot below.
![image](images/ai-core-gpt4o-consumption/img/handwrittenTextSDK.png)

For more information on the models refer to [Hello GPT-4o](https://openai.com/index/hello-gpt-4o/)

## How this chapter was checked

- **20 Dec 2026, at your request:** the five examples were changed to send the downloaded image as a base64 data URL (the note at the top of 14.1). SAP's code built `image_base64` but sent only the link.
- **Run:** all five code blocks, Python 3.13, downloading SAP's real images from GitHub. The model call was a stand-in, so no answer from GPT-4o was checked. The messages carried `data:image/jpeg;base64,…` (four JPEGs) and `data:image/png;base64,…` (the handwriting PNG).

Previous: [Tutorial: Multimodal Response Assistant Chatbot Using SAP AI Core](tutorial-ai-core-genaihub-multimodal-usage.md) · Next: [Tutorial: Batch Consumption](tutorial-ai-core-genaihub-batch-consumption.md)

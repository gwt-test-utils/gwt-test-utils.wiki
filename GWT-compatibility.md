An important thing to know about **gwt-test-utils** is that it relies on _GWT internal APIs_.

So, when a new _GWT_ version is released, its compatibility with the current version of **gwt-test-utils** cannot be ensured. 
In order to make them work together, we may have to apply some modifications on the framework internal APIs ; those changes could, in turn, break the framework's compatibility with older versions of _GWT_.

**We only maintain the lastest version of GWT.** Older versions are still available.

Here is a recap of the latest versions of the frameworks compatible with a given _GWT_ version :

<table>
    <tr>
        <th>GWT version</th>
        <th>Lastest gwt-test-utils-compatible version</th>
        <th>JDK Compatibility</th>
    </tr>
    <tr>
        <td>GWT 2.8.2</td>
        <td>gwt-test-utils-0.61</td>
        <td>JDK8+</td>
    </tr>
    <tr>
        <td>GWT 2.8.1</td>
        <td>gwt-test-utils-0.58</td>
        <td>JDK8+</td>
    </tr>
    <tr>
        <td>GWT 2.8.0</td>
        <td>gwt-test-utils-0.58</td>
        <td>JDK8+</td>
    </tr>
    <tr>
        <td>GWT 2.8.0</td>
        <td>gwt-test-utils-0.53</td>
        <td>JDK7+</td>
    </tr>
    <tr>
        <td>GWT 2.7.0</td>
        <td>gwt-test-utils-0.51</td>
        <td>JDK7+</td>
    </tr>
    <tr>
        <td>GWT 2.6.0</td>
        <td>gwt-test-utils-0.47</td>
        <td>JDK7+</td>
    </tr>
    <tr>
        <td>GWT 2.5.1</td>
        <td>gwt-test-utils-0.46</td>
        <td>JDK7+</td>
    </tr>
    <tr>
        <td>GWT 2.5.0</td>
        <td>gwt-test-utils-0.44</td>
        <td>JDK7+</td>
    </tr>
    <tr>
        <td>GWT 2.4.0</td>
        <td>gwt-test-utils-0.42</td>
        <td>JDK7+</td>
    </tr>
    <tr>
        <td>GWT 2.3.0</td>
        <td>gwt-test-utils-0.33.4</td>
        <td>JDK7+</td>
    </tr>
    <tr>
        <td>GWT 2.2.0</td>
        <td>gwt-test-utils-0.28.11</td>
        <td>JDK7+</td>
    </tr>
    <tr>
        <td>GWT 2.1.1</td>
        <td>gwt-test-utils-0.25.8</td>
        <td>JDK7+</td>
    </tr>
    <tr>
        <td>GWT 2.1.0</td>
        <td>gwt-test-utils-0.25.8</td>
        <td>JDK7+</td>
    </tr>
    <tr>
        <td>GWT 2.0.4</td>
        <td>gwt-test-utils-0.22.8</td>
        <td>JDK7+</td>
    </tr>
    <tr>
        <td>GWT 2.0.3</td>
        <td>gwt-test-utils-0.22.8</td>
        <td>JDK7+</td>
    </tr>
    <tr>
        <td>GWT 2.0.2</td>
        <td>gwt-test-utils-0.22.8</td>
        <td>JDK7+</td>
    </tr>
    <tr>
        <td>GWT 2.0.1</td>
        <td>gwt-test-utils-0.22.8</td>
        <td>JDK7+</td>
    </tr>
  
</table>
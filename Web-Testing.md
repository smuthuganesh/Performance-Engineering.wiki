* - stack trace versus thread dump
* - core vs heap dump

# Web  

## Intermediate
### Offline Web Applications		Approx. 3 Weeks		Using IndexedDB & Service Worker
### Web Tooling & Automation		Approx. 3 Weeks		Gulp, Sass, and BabelJS, Oh My!
### HTML5 Canvas				Approx. 2 Weeks		From Pixels to Animation!
### Intro to Progressive Web Apps		Approx. 2 Weeks		Web Apps for the Next Billion Users
### Responsive Images			Approx. 2 Weeks		Fewer Bytes, Faster Loads
### Building High Conversion Web Forms	Approx. 2 Weeks		Forms Rock!
### Responsive Web Design Fundamentals	Approx. 2 Weeks		Great Experiences on Any Device
### Website Performance Optimization	Approx. 1 Weeks		The Critical Rendering Path

## Advanced
### Front End Frameworks			Approx. 8 Weeks		Backbone, Angular, Ember
### Client-Server Communication		Approx. 5 Weeks		HTTP/1 to HTTP/2 and all things Security
### Browser Rendering Optimization	Approx. 1 Months		Building 60 FPS Web Apps
### JavaScript Promises			Approx. 3 Weeks		Async Work Made Easy
### Web Accessibility			Approx. 2 Weeks		Developing with Empathy

* I/O Stack
* -----------------
* storage I/O Stack (layers: block I/O layer, I/O scheduler, SCSI, nvme)
* Disk I/O (refers to any storage I/O type)
* Application => File System => Storage device
* File systems: caching, read ahead, buffering, and asynchronous I/O
* volume managers for grouping multiple devices, and a device mapper for creating virtual devices.

* Performance issues:
* -----------------
* Disk I/O: I/O latency

* LEARNING OBJECTIVES:
* -----------------
* Understand the I/O stack and the role of Linux I/O schedulers

* Learn a strategy for successful analysis of disk I/O performance

* Identify issues of disk I/O latency outliers

* Analyze multi-modal disk I/O distributions

* Identify which code paths are issuing disk I/O, and their latency

* Analyze I/O scheduler latency

* Use bpftrace one-liners to explore disk I/O in custom ways

Welcome to the flask-build-moviesite wiki!

- sql

```sql
# ************************************************************
# Sequel Pro SQL dump
# Version 4541
#
# http://www.sequelpro.com/
# https://github.com/sequelpro/sequelpro
#
# Host: 127.0.0.1 (MySQL 5.7.23)
# Database: movie
# Generation Time: 2018-11-22 09:06:54 +0000
# ************************************************************


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8 */;
/*!40014 SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0 */;
/*!40101 SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO' */;
/*!40111 SET @OLD_SQL_NOTES=@@SQL_NOTES, SQL_NOTES=0 */;


# Dump of table admin
# ------------------------------------------------------------

DROP TABLE IF EXISTS `admin`;

CREATE TABLE `admin` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(100) DEFAULT NULL,
  `pwd` varchar(100) DEFAULT NULL,
  `is_super` smallint(6) DEFAULT NULL,
  `role_id` int(11) DEFAULT NULL,
  `addtime` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `name` (`name`),
  KEY `role_id` (`role_id`),
  KEY `ix_admin_addtime` (`addtime`),
  CONSTRAINT `admin_ibfk_1` FOREIGN KEY (`role_id`) REFERENCES `role` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

LOCK TABLES `admin` WRITE;
/*!40000 ALTER TABLE `admin` DISABLE KEYS */;

INSERT INTO `admin` (`id`, `name`, `pwd`, `is_super`, `role_id`, `addtime`)
VALUES
	(1,'imoocmovie','pbkdf2:sha256:50000$GQ6C5HLU$b5096c1a9390346166f98e521a83b89609d8ad0d05f52e2646ec441d4752a2f3',0,1,'2018-10-21 11:15:59'),
	(2,'hello','pbkdf2:sha256:50000$fbqxYt4Y$ceb8d270ddab8ab498c007b36e1b4551537db0753486129c1270c90069df3ef3',0,1,'2018-10-21 19:25:18');

/*!40000 ALTER TABLE `admin` ENABLE KEYS */;
UNLOCK TABLES;


# Dump of table adminlog
# ------------------------------------------------------------

DROP TABLE IF EXISTS `adminlog`;

CREATE TABLE `adminlog` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `admin_id` int(11) DEFAULT NULL,
  `ip` varchar(100) DEFAULT NULL,
  `addtime` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `admin_id` (`admin_id`),
  KEY `ix_adminlog_addtime` (`addtime`),
  CONSTRAINT `adminlog_ibfk_1` FOREIGN KEY (`admin_id`) REFERENCES `admin` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table auth
# ------------------------------------------------------------

DROP TABLE IF EXISTS `auth`;

CREATE TABLE `auth` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(100) DEFAULT NULL,
  `url` varchar(255) DEFAULT NULL,
  `addtime` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `name` (`name`),
  UNIQUE KEY `url` (`url`),
  KEY `ix_auth_addtime` (`addtime`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

LOCK TABLES `auth` WRITE;
/*!40000 ALTER TABLE `auth` DISABLE KEYS */;

INSERT INTO `auth` (`id`, `name`, `url`, `addtime`)
VALUES
	(2,'电影添加','/admin/movie/add/','2018-10-26 00:49:34'),
	(5,'标签添加','/admin/tag/add/','2018-10-26 01:13:04'),
	(6,'标签删除','/admin/tag/del/<int:id>/','2018-10-26 17:05:01'),
	(7,'标签编辑','/admin/tag/edit/<int:id>/','2018-10-26 17:05:50'),
	(8,'标签列表（分页）','/admin/tag/list/<int:page>/','2018-10-26 17:06:18'),
	(9,'上映预告添加','/admin/preview/add/','2018-10-26 17:13:02'),
	(10,'电影删除','/admin/movie/del/<int:id>/','2018-10-26 17:15:41'),
	(11,'标签列表','/admin/tag/list/','2018-10-27 01:45:40'),
	(12,'后台首页','/admin/','2018-10-27 01:53:35'),
	(13,'电影列表','/admin/movie/list/','2018-10-27 01:55:30'),
	(14,'电影列表（分页）','/admin/movie/list/<int:page>/','2018-10-27 01:55:49'),
	(16,'电影编辑','/admin/movie/edit/<int:id>/','2018-10-27 01:58:43'),
	(17,'上映预告列表','/admin/preview/list/','2018-10-27 01:59:59'),
	(18,'上映预告列表（分页）','/admin/preview/list/<int:page>/','2018-10-27 02:00:20'),
	(19,'上映预告删除','/admin/preview/del/<int:id>/','2018-10-27 02:00:36'),
	(20,'上映预告编辑','/admin/preview/edit/<int:id>/','2018-10-27 02:00:51'),
	(21,'会员列表','/admin/user/list/','2018-10-27 02:01:31'),
	(22,'会员列表（分页）','/admin/user/list/<int:page>/','2018-10-27 02:01:47'),
	(23,'会员查看','/admin/user/view/<int:id>/','2018-10-27 02:02:05'),
	(24,'评论列表','/admin/comment/list/','2018-10-27 02:02:24'),
	(25,'评论列表（分页）','/admin/comment/list/<int:page>/','2018-10-27 02:02:56'),
	(26,'评论删除','/admin/comment/del/<int:id>/','2018-10-27 02:03:11'),
	(27,'电影收藏列表','/admin/moviecol/list/','2018-10-27 02:03:24'),
	(28,'电影收藏列表（分页）','/admin/moviecol/list/<int:page>/','2018-10-27 02:03:38'),
	(29,'电影收藏删除','/admin/moviecol/del/<int:id>/','2018-10-27 02:03:54'),
	(30,'操作日志列表','/admin/oplog/list/','2018-10-27 02:04:08'),
	(31,'操作日志列表（分页）','/admin/oplog/list/<int:page>/','2018-10-27 02:04:31'),
	(32,'管理员登陆日志列表','/admin/adminloginlog/list/','2018-10-27 02:04:54'),
	(33,'管理员登陆日志列表（分页）','/admin/adminloginlog/list/<int:page>/','2018-10-27 02:05:10'),
	(34,'会员登陆日志列表','/admin/userloginlog/list/','2018-10-27 02:05:29'),
	(35,'会员登陆日志列表（分页）','/admin/userloginlog/list/<int:page>/','2018-10-27 02:05:54'),
	(36,'权限添加','/admin/auth/add/','2018-10-27 02:06:08'),
	(37,'权限列表','/admin/auth/list/','2018-10-27 02:06:22'),
	(38,'权限列表（分页）','/admin/auth/list/<int:page>/','2018-10-27 02:06:37'),
	(39,'权限删除','/admin/auth/del/<int:id>/','2018-10-27 02:06:55'),
	(40,'权限编辑','/admin/auth/edit/<int:id>/','2018-10-27 02:07:13'),
	(41,'角色添加','/admin/role/add/','2018-10-27 02:07:26'),
	(42,'角色列表','/admin/role/list/','2018-10-27 02:07:44'),
	(43,'角色列表（分页）','/admin/role/list/<int:page>/','2018-10-27 02:08:00'),
	(44,'角色删除','/admin/role/del/<int:id>/','2018-10-27 02:08:14'),
	(45,'角色编辑','/admin/role/edit/<int:id>/','2018-10-27 02:08:29'),
	(46,'管理员添加','/admin/admin/add/','2018-10-27 02:08:49'),
	(47,'管理员列表','/admin/admin/list/','2018-10-27 02:09:05'),
	(48,'管理员列表（分页）','/admin/admin/list/<int:page>/','2018-10-27 02:09:20');

/*!40000 ALTER TABLE `auth` ENABLE KEYS */;
UNLOCK TABLES;


# Dump of table comment
# ------------------------------------------------------------

DROP TABLE IF EXISTS `comment`;

CREATE TABLE `comment` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `content` text,
  `movie_id` int(11) DEFAULT NULL,
  `user_id` int(11) DEFAULT NULL,
  `addtime` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `movie_id` (`movie_id`),
  KEY `user_id` (`user_id`),
  KEY `ix_comment_addtime` (`addtime`),
  CONSTRAINT `comment_ibfk_1` FOREIGN KEY (`movie_id`) REFERENCES `movie` (`id`),
  CONSTRAINT `comment_ibfk_2` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table movie
# ------------------------------------------------------------

DROP TABLE IF EXISTS `movie`;

CREATE TABLE `movie` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `title` varchar(255) DEFAULT NULL,
  `url` varchar(255) DEFAULT NULL,
  `info` text,
  `logo` varchar(255) DEFAULT NULL,
  `star` smallint(6) DEFAULT NULL,
  `playnum` bigint(20) DEFAULT NULL,
  `commentnum` bigint(20) DEFAULT NULL,
  `tag_id` int(11) DEFAULT NULL,
  `area` varchar(255) DEFAULT NULL,
  `release_time` date DEFAULT NULL,
  `length` varchar(100) DEFAULT NULL,
  `addtime` datetime DEFAULT NULL,
  `uuid` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `title` (`title`),
  UNIQUE KEY `url` (`url`),
  UNIQUE KEY `uuid` (`uuid`),
  KEY `tag_id` (`tag_id`),
  KEY `ix_movie_addtime` (`addtime`),
  CONSTRAINT `movie_ibfk_1` FOREIGN KEY (`tag_id`) REFERENCES `tag` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table moviecol
# ------------------------------------------------------------

DROP TABLE IF EXISTS `moviecol`;

CREATE TABLE `moviecol` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `movie_id` int(11) DEFAULT NULL,
  `user_id` int(11) DEFAULT NULL,
  `addtime` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `movie_id` (`movie_id`),
  KEY `user_id` (`user_id`),
  KEY `ix_moviecol_addtime` (`addtime`),
  CONSTRAINT `moviecol_ibfk_1` FOREIGN KEY (`movie_id`) REFERENCES `movie` (`id`),
  CONSTRAINT `moviecol_ibfk_2` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table oplog
# ------------------------------------------------------------

DROP TABLE IF EXISTS `oplog`;

CREATE TABLE `oplog` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `admin_id` int(11) DEFAULT NULL,
  `ip` varchar(100) DEFAULT NULL,
  `reason` varchar(600) DEFAULT NULL,
  `addtime` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `admin_id` (`admin_id`),
  KEY `ix_oplog_addtime` (`addtime`),
  CONSTRAINT `oplog_ibfk_1` FOREIGN KEY (`admin_id`) REFERENCES `admin` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table preview
# ------------------------------------------------------------

DROP TABLE IF EXISTS `preview`;

CREATE TABLE `preview` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `title` varchar(255) DEFAULT NULL,
  `logo` varchar(255) DEFAULT NULL,
  `addtime` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `title` (`title`),
  KEY `ix_preview_addtime` (`addtime`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table role
# ------------------------------------------------------------

DROP TABLE IF EXISTS `role`;

CREATE TABLE `role` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(100) DEFAULT NULL,
  `auths` varchar(600) DEFAULT NULL,
  `addtime` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `name` (`name`),
  KEY `ix_role_addtime` (`addtime`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

LOCK TABLES `role` WRITE;
/*!40000 ALTER TABLE `role` DISABLE KEYS */;

INSERT INTO `role` (`id`, `name`, `auths`, `addtime`)
VALUES
	(1,'超级管理员','35,34,23,22,21,8,11,7,6,5,43,42,45,44,41,18,17,20,19,9,31,30,28,27,29,14,13,16,10,2,25,24,26,38,37,40,39,36,33,32,48,47,46,12','2018-10-21 11:13:48');

/*!40000 ALTER TABLE `role` ENABLE KEYS */;
UNLOCK TABLES;


# Dump of table tag
# ------------------------------------------------------------

DROP TABLE IF EXISTS `tag`;

CREATE TABLE `tag` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(100) DEFAULT NULL,
  `addtime` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `name` (`name`),
  KEY `ix_tag_addtime` (`addtime`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table user
# ------------------------------------------------------------

DROP TABLE IF EXISTS `user`;

CREATE TABLE `user` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(100) DEFAULT NULL,
  `pwd` varchar(100) DEFAULT NULL,
  `email` varchar(100) DEFAULT NULL,
  `phone` varchar(11) DEFAULT NULL,
  `info` text,
  `face` varchar(255) DEFAULT NULL,
  `addtime` datetime DEFAULT NULL,
  `uuid` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `name` (`name`),
  UNIQUE KEY `email` (`email`),
  UNIQUE KEY `phone` (`phone`),
  UNIQUE KEY `uuid` (`uuid`),
  KEY `ix_user_addtime` (`addtime`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;



# Dump of table userlog
# ------------------------------------------------------------

DROP TABLE IF EXISTS `userlog`;

CREATE TABLE `userlog` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) DEFAULT NULL,
  `ip` varchar(100) DEFAULT NULL,
  `addtime` datetime DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `user_id` (`user_id`),
  KEY `ix_userlog_addtime` (`addtime`),
  CONSTRAINT `userlog_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;




/*!40111 SET SQL_NOTES=@OLD_SQL_NOTES */;
/*!40101 SET SQL_MODE=@OLD_SQL_MODE */;
/*!40014 SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS */;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;

```